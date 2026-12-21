// ==UserScript==
// @name         Tritox - Ann Lead Scraper
// @namespace    https://tritoxtechnologies.com/
// @version      1.6.2
// @description  Export Ann leads with Ohio parcel lookup, County Auditor owner-name verification and links; no notes or tags are changed.
// @match        https://app.agencyzoom.com/referral/pipeline*
// @run-at       document-idle
// @grant        GM_xmlhttpRequest
// @connect      *
// ==/UserScript==

(() => {
  'use strict';

  if (window.top !== window.self) return;

  const PIPELINE_NAME = '1 New Personal Leads';
  if (!location.pathname.startsWith('/referral/pipeline')) return;
  if (document.getElementById('tritox-ann-export-panel')) return;

  const clean = (s) => String(s ?? '').replace(/\s+/g, ' ').trim();
  const pause = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

  function workflowIsCorrect() {
    return [...document.querySelectorAll('h1,h2,h3,button,a,span,div')].some(el =>
      el.children.length === 0 && clean(el.textContent) === PIPELINE_NAME && el.getClientRects().length > 0);
  }

  function currentFilter() {
    return clean(document.querySelector('#currentPipelineFilter .editing_filter_name')?.textContent) || 'Current filter';
  }

  function getNewColumn() {
    const columns = [...document.querySelectorAll('.dd-column')];
    return columns.find((col) => clean(col.querySelector('.dd-header h2')?.textContent).toLowerCase() === 'new') || null;
  }

  function arrowAvailable(column, direction) {
    const arrow = column?.querySelector(`.dd-pagination a.${direction}.paging`);
    return !!arrow && !arrow.classList.contains('inactive') &&
      arrow.getAttribute('aria-disabled') !== 'true';
  }

  function pageInfo(column = getNewColumn()) {
    if (!column) return null;
    const text = clean(column.querySelector('.dd-pagination span')?.textContent);
    const m = text.match(/^(\d+)\s*\/\s*(\d+)$/);
    if (m && Number(m[1]) > 0 && Number(m[2]) > 0)
      return { page: Number(m[1]), pages: Number(m[2]) };
    // AgencyZoom can omit pagination entirely for a single or empty page.
    if (!arrowAvailable(column, 'prev') && !arrowAvailable(column, 'next'))
      return { page: 1, pages: 1 };
    return null;
  }

  function cardRows(column = getNewColumn()) {
    if (!column) return [];
    return [...column.querySelectorAll('.dd-cards .dd-card')]
      .map((card) => {
        const name = clean(card.querySelector('a.customer')?.textContent);
        const id = clean(card.dataset.id || card.querySelector('a.customer')?.getAttribute('rel'));
        const href = card.querySelector('a.customer')?.getAttribute('href') || '';
        return { id, name, href };
      })
      .filter((x) => x.name);
  }

  function pageSignature(column = getNewColumn()) {
    if (!column) return '';
    const info = pageInfo(column);
    const ids = cardRows(column).map((x) => x.id || x.name).join('|');
    return `${info?.page ?? '?'}:${info?.pages ?? '?'}:${ids}`;
  }

  async function waitFor(condition, timeout = 30000, interval = 200, message = 'Timed out waiting for AgencyZoom.') {
    const end = Date.now() + timeout;
    while (Date.now() < end) {
      if (stopped) throw new Error('Stopped by user.');
      try {
        const value = condition();
        if (value) return value;
      } catch (_) {}
      await pause(interval);
    }
    throw new Error(message);
  }

  async function waitForPipelineLoaded() {
    let sig = '', since = Date.now();
    await waitFor(() => {
      const col = getNewColumn();
      if (!col || !pageInfo(col) || window.jQuery?.active > 0) { since = Date.now(); return false; }
      const next = pageSignature(col);
      if (sig !== next) { sig = next; since = Date.now(); }
      return Date.now() - since >= 1200;
    });
  }

  async function clickPageArrow(direction) {
    const col = getNewColumn();
    if (!col) throw new Error('New column was not found.');
    const infoBefore = pageInfo(col);
    const sigBefore = pageSignature(col);
    const arrow = col.querySelector(`.dd-pagination a.${direction}.paging`);
    if (!arrow || arrow.classList.contains('inactive') || arrow.getAttribute('aria-disabled') === 'true') return false;

    arrow.click();

    let stableSig = '', stableSince = Date.now();
    await waitFor(() => {
      const nowCol = getNewColumn();
      const nowInfo = pageInfo(nowCol);
      if (!nowCol || !nowInfo || (window.jQuery && window.jQuery.active > 0)) return false;
      const nowSig = pageSignature(nowCol);
      const moved = direction === 'next' ? nowInfo.page > infoBefore.page : nowInfo.page < infoBefore.page;
      if (!moved || nowSig === sigBefore) return false;
      if (nowSig !== stableSig) { stableSig = nowSig; stableSince = Date.now(); }
      return Date.now() - stableSince >= 900;
    }, 30000, 200, 'Pagination did not finish loading.');

    return true;
  }

  async function scrapeCurrentFilter(accountCfg, globalMap) {
    await waitForPipelineLoaded();
    const local = new Map();
    // Include the currently displayed page, then move forward only.
    const directions = ['next'];
    let steps = 0;
    for (const direction of directions) {
      while (true) {
        if (stopped) throw new Error('Stopped by user.');
        if (!workflowIsCorrect() || currentFilter() !== accountCfg.filter) throw new Error('Pipeline or filter changed. Collected rows are retained.');
        const col = await waitFor(() => getNewColumn(), 20000, 200, 'New column disappeared.');
        const info = pageInfo(col);
        if (!info) throw new Error(`Could not read pagination for ${accountCfg.filter}.`);
        const newLeads = [];
        cardRows(col).forEach((lead, index) => {
          const key = lead.id ? `${accountCfg.filter}:${lead.id}` : `${accountCfg.filter}:name:${lead.name}`;
          if (!local.has(key)) {
            const row = { ...lead, account: accountCfg.account, page: info.page, index };
            local.set(key, row);
            globalMap.set(key, row);
            newLeads.push(row);
          }
        });
        setStatus(`${accountCfg.filter} → ${accountCfg.account}: collecting page ${info.page}/${info.pages}, ${local.size} names…`);
        await enrichContacts(newLeads, `${accountCfg.account} · page ${info.page}/${info.pages}`);
        if (!arrowAvailable(getNewColumn(), direction)) break;
        if (++steps > 1000) throw new Error(`Page navigation limit reached for ${accountCfg.filter}.`);
        if (!await clickPageArrow(direction)) break;
      }
    }
    // Keep the current-page → last-page order in the exported sheet.
    [...local.entries()].sort((a, b) => a[1].page - b[1].page || a[1].index - b[1].index)
      .forEach(([key, lead]) => globalMap.set(key, { ...lead }));
    return local.size;
  }


  function fieldByLabel(doc, labels, selector = '') {
    const normal = s => clean(s).replace(/[:*]/g, '').toLowerCase();
    const wanted = labels.map(normal);
    for (const label of doc.querySelectorAll('label')) {
      if (!wanted.includes(normal(label.textContent))) continue;
      const el = (label.htmlFor && doc.getElementById(label.htmlFor)) ||
        label.querySelector('input,select,textarea') ||
        label.parentElement?.querySelector('input:not([type="hidden"]),select,textarea');
      if (el) return el;
    }
    for (const el of doc.querySelectorAll('input,select,textarea')) {
      if (wanted.includes(normal(el.getAttribute('aria-label'))) ||
          wanted.includes(normal(el.getAttribute('placeholder')))) return el;
    }
    return selector ? doc.querySelector(selector) : null;
  }

  function formatDOB(raw) {
    const text = clean(raw);
    const iso = text.match(/^(\d{4})-(\d{2})-(\d{2})(?:T.*)?$/);
    return iso ? `${iso[2]}/${iso[3]}/${iso[1]}` : text;
  }


  function readLeadSource(root) {
    return clean(root.querySelector('.origin-vendor-sync .vendorName, span.vendorName')?.textContent);
  }

  // The contact partial may omit the header. Read that header on the actual
  // matching lead only; never substitute the lead ID, tags, or previous source.
  async function loadLeadSource(lead) {
    const expected = new URL(detailURL(lead)).searchParams.get('id');
    const filter = currentFilter();
    const page = pageInfo()?.page;
    const card = [...(getNewColumn()?.querySelectorAll('.dd-cards .dd-card') || [])].find(card => {
      const a = card.querySelector('a.customer');
      try { return new URL(detailURL({id:clean(card.dataset.id || a?.getAttribute('rel')), href:a?.getAttribute('href') || ''})).searchParams.get('id') === expected; }
      catch (_) { return false; }
    });
    const link = card?.querySelector('a.customer');
    if (!link) throw Error('Lead Source: matching lead card unavailable.');
    if (stopped) throw Error('Stopped by user.');
    // Observe a fresh header render, not a value left over from another lead.
    const dock = document.querySelector('#notePanel');
    if (!dock) throw Error('Lead Source: lead panel unavailable.');
    let changed = false, lastChange = Date.now();
    const observer = new MutationObserver(records => {
      if (records.some(r => r.target.nodeType === 1 ? r.target.closest('.az-dock__header') : r.target.parentElement?.closest('.az-dock__header'))) {
        changed = true; lastChange = Date.now();
      }
    });
    observer.observe(dock, {subtree:true, childList:true, characterData:true, attributes:true});
    try {
      link.click();
      return await waitFor(() => {
        if (currentFilter() !== filter || pageInfo()?.page !== page) return false;
        const header = dock.querySelector('.az-dock__header');
        const id = clean(header?.textContent).match(/\bID\s*:\s*(\d+)/i)?.[1];
        const source = header && readLeadSource(header);
        if (changed && Date.now() - lastChange >= 650 && header?.getClientRects().length && id === expected && source) return source;
        return false;
      }, 8000, 150, 'Lead Source could not be verified for this lead; left blank.');
    } finally { observer.disconnect(); }
  }

  async function enrichSources(leads) {
    const filter = currentFilter(), page = pageInfo()?.page;
    try {
      for (const [index, lead] of leads.entries()) {
        if (stopped) throw Error('Stopped by user.');
        if (currentFilter() !== filter || pageInfo()?.page !== page) throw Error('Page or filter changed while reading lead sources.');
        if (lead.leadSource) continue;
        setStatus(`Reading Lead Source ${index + 1}/${leads.length} on this page…`);
        try { lead.leadSource = await loadLeadSource(lead); }
        catch (err) {
          if (stopped) throw err;
          lead.leadSource = '';
          detailIssues.push(`${lead.name}: ${err.message}`);
        }
      }
    } finally {
      document.querySelector('#notePanel .az-dock__dim')?.click();
      $('#tx-issues').textContent = detailIssues.join('\n');
      $('#tx-issues').style.display = detailIssues.length ? 'block' : 'none';
    }
  }

  function readContact(doc) {
    const fields = {
      email: fieldByLabel(doc, ['Email'], '#customerreferral-email'),
      phone: fieldByLabel(doc, ['Phone', 'Primary Phone', 'Phone Number']),
      dob: fieldByLabel(doc, ['Date of Birth', 'DOB', 'Birth Date']),
      street: fieldByLabel(doc, ['Street Address'], '#customerreferral-address1'),
      line2: fieldByLabel(doc, ['Street Address2', 'Street Address 2']),
      city: fieldByLabel(doc, ['City'], '#customerreferral-city'),
      state: fieldByLabel(doc, ['State'], 'select#state'),
      zip: fieldByLabel(doc, ['Postal Code', 'Zip Code', 'ZIP'], '#customerreferral-zip')
    };
    if (!fields.email || !fields.street) return null;
    const val = key => clean(fields[key]?.value);
    const state = fields.state;
    const stateText = state?.value ? clean(state.selectedOptions?.[0]?.textContent || state.value) : '';
    const street = [val('street'), val('line2')].filter(Boolean).join(', ');
    const city = val('city');
    const zip = val('zip');
    return {
      email: val('email'), phone: val('phone'), dob: formatDOB(val('dob')),
      leadSource: readLeadSource(doc),
      street, city, state: stateText, zip,
      address: [street, city, stateText, zip].filter(Boolean).join(', '),
      missingFields: ['email','phone','dob'].filter(key => !fields[key])
    };
  }

  function detailURL(lead) {
    let id = clean(lead.id);
    if (!/^\d+$/.test(id) && lead.href) {
      const link = new URL(lead.href, location.origin);
      if (link.origin === location.origin) id = link.searchParams.get('id') || '';
    }
    if (!/^\d+$/.test(id)) throw new Error('No numeric lead ID on card.');
    const url = new URL('/referral/detail-tab', location.origin);
    url.searchParams.set('id', id);
    return url.href;
  }

  async function loadContact(lead) {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), 10000);
    const stopPoll = setInterval(() => { if (stopped) controller.abort(); }, 150);
    try {
      const response = await fetch(detailURL(lead), {
        method: 'GET', credentials: 'same-origin', signal: controller.signal,
        headers: { 'X-Requested-With': 'XMLHttpRequest', 'Accept': 'text/html' }
      });
      if (!response.ok) throw new Error(`Detail request returned HTTP ${response.status}.`);
      const contact = readContact(new DOMParser().parseFromString(await response.text(), 'text/html'));
      if (!contact) throw new Error('Detail response did not contain address/email fields.');
      return contact;
    } catch (err) {
      if (stopped) throw new Error('Stopped by user.');
      if (err.name === 'AbortError') throw new Error('Detail request timed out after 10 seconds.');
      throw err;
    } finally { clearTimeout(timer); clearInterval(stopPoll); }
  }

  async function fetchJSON(url, timeout = 15000) {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), timeout);
    const stopPoll = setInterval(() => { if (stopped) controller.abort(); }, 150);
    try {
      const response = await fetch(url, { signal: controller.signal, headers: { 'Accept': 'application/json' } });
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      const data = await response.json();
      if (data?.error) throw new Error(data.error.message || 'Ohio service returned an error.');
      return data;
    } catch (err) {
      if (stopped) throw new Error('Stopped by user.');
      if (err.name === 'AbortError') throw new Error('Ohio property request timed out.');
      throw err;
    } finally { clearTimeout(timer); clearInterval(stopPoll); }
  }

  function addressCore(value) {
    const words = clean(value).toUpperCase().replace(/[^A-Z0-9 ]/g, ' ').split(/\s+/).filter(Boolean);
    const number = words.find(word => /^\d+[A-Z]?$/.test(word)) || '';
    const ignored = new Set([
      'OH','OHIO','USA','N','S','E','W','NORTH','SOUTH','EAST','WEST',
      'ST','STREET','RD','ROAD','AVE','AVENUE','DR','DRIVE','LN','LANE',
      'BLVD','BOULEVARD','CT','COURT','PL','PLACE','PKWY','PARKWAY',
      'HWY','HIGHWAY','TRL','TRAIL','CIR','CIRCLE','WAY','SQ','SQUARE',
      'APT','APARTMENT','UNIT','STE','SUITE'
    ]);
    const streetWords = words.filter(word =>
      word !== number && !ignored.has(word) && !/^\d{5}(?:\d{4})?$/.test(word)
    );
    return { number, streetWords };
  }

  function samePropertyAddress(first, second) {
    const a = addressCore(first), b = addressCore(second);
    if (!a.number || !b.number || a.number !== b.number) return false;
    return a.streetWords.some(word => word.length > 2 && b.streetWords.includes(word));
  }

  function countyLabel(value) {
    const county = clean(value);
    return county ? `${county.replace(/\s+County$/i, '')} County` : 'County unavailable';
  }

  // Read the County Auditor page through Tampermonkey so cross-domain auditor sites can be checked.
  async function fetchAuditorHTML(url, timeout = 18000) {
    if (typeof GM_xmlhttpRequest !== 'function') {
      throw new Error('Tampermonkey auditor access is unavailable. Reinstall this version and allow auditor connections.');
    }
    const target = new URL(url, location.href);
    if (!['http:', 'https:'].includes(target.protocol)) throw new Error('Invalid County Auditor URL.');

    return new Promise((resolve, reject) => {
      let request = null;
      let settled = false;
      const finish = (fn, value) => {
        if (settled) return;
        settled = true;
        clearInterval(stopPoll);
        fn(value);
      };
      const stopPoll = setInterval(() => {
        if (stopped && !settled) {
          try { request?.abort(); } catch (_) {}
          finish(reject, new Error('Stopped by user.'));
        }
      }, 150);

      try {
        request = GM_xmlhttpRequest({
          method: 'GET',
          url: target.href,
          responseType: 'text',
          anonymous: true,
          timeout,
          headers: { Accept: 'text/html,application/xhtml+xml,*/*' },
          onload: response => {
            if (response.status >= 200 && response.status < 400) {
              finish(resolve, response.responseText || response.response || '');
            } else {
              finish(reject, new Error(`County Auditor returned HTTP ${response.status || 'unknown'}.`));
            }
          },
          onerror: () => finish(reject, new Error('County Auditor page could not be reached.')),
          ontimeout: () => finish(reject, new Error('County Auditor page timed out.'))
        });
        if (stopped && !settled) {
          try { request?.abort(); } catch (_) {}
          finish(reject, new Error('Stopped by user.'));
        }
      } catch (err) {
        finish(reject, new Error(`County Auditor request failed: ${err.message || err}`));
      }
    });
  }

  function extractAuditorOwnerName(htmlText) {
    const doc = new DOMParser().parseFromString(String(htmlText || ''), 'text/html');
    const labelPattern = /^(?:current\s+)?owner(?:\s+name)?$/i;
    const candidateName = value => {
      const valueClean = clean(value).replace(/^(?:owner(?:\s+name)?|current\s+owner)\s*[:|=-]\s*/i, '');
      if (!valueClean || valueClean.length > 110) return '';
      if (/^(?:owner|address|sold\b|appraised\b|valuation\b|property\b|parcel\b|mailing\b|deeded\b|tax payer\b)/i.test(valueClean)) return '';
      return valueClean;
    };

    // First try structured table rows, which many county auditor sites use.
    for (const row of [...doc.querySelectorAll('tr')]) {
      const cells = [...row.querySelectorAll('th,td')].map(cell => clean(cell.textContent));
      if (cells.length >= 2 && labelPattern.test(cells[0])) {
        const found = candidateName(cells[1]);
        if (found) return found;
      }
    }

    // Convert common block boundaries to line breaks, then inspect owner headings/labels.
    const bodyHTML = doc.body?.innerHTML || '';
    const separatedHTML = bodyHTML
      .replace(/<br\s*\/?\s*>/gi, '\n')
      .replace(/<\/(?:div|p|tr|td|th|h[1-6]|li|dt|dd|section|article|header|footer|main|ul|ol)>/gi, '\n');
    const lineDoc = new DOMParser().parseFromString(separatedHTML, 'text/html');
    const lines = (lineDoc.body?.textContent || '')
      .split(/[\r\n]+/).map(clean).filter(Boolean);

    for (let i = 0; i < lines.length; i++) {
      const inline = lines[i].match(/^(?:current\s+)?owner(?:\s+name)?\s*[:|=-]\s*(.+)$/i);
      if (inline) {
        const found = candidateName(inline[1]);
        if (found) return found;
      }
      if (labelPattern.test(lines[i])) {
        const found = candidateName(lines[i + 1] || '');
        if (found) return found;
      }
    }

    // Some sites label the recorded owner's name as "Mailing Name" under Deeded Owner Address.
    for (let i = 0; i < lines.length; i++) {
      const inline = lines[i].match(/^mailing\s+name\s*[:|=-]\s*(.+)$/i);
      if (inline) {
        const found = candidateName(inline[1]);
        if (found) return found;
      }
      if (/^mailing\s+name$/i.test(lines[i])) {
        const found = candidateName(lines[i + 1] || '');
        if (found) return found;
      }
    }
    return '';
  }

  function normalizedNameTokens(value) {
    const ignored = new Set([
      'MR','MRS','MS','MISS','DR','JR','SR','II','III','IV','V','ESQ','MD','DDS','PHD',
      'THE','TRUST','TRUSTEE','REVOCABLE','IRREVOCABLE','ESTATE','LLC','INC','INCORPORATED',
      'CORP','CORPORATION','CO','COMPANY','LTD','LP','LLP','PLC','ETAL','AND'
    ]);
    return clean(value).toUpperCase().normalize('NFD').replace(/[\u0300-\u036f]/g, '')
      .replace(/&/g, ' AND ').replace(/[^A-Z0-9 ]/g, ' ').split(/\s+/)
      .filter(token => token.length > 1 && !ignored.has(token));
  }

  function ownerNameMatches(leadName, ownerName) {
    const leadTokens = normalizedNameTokens(leadName);
    const ownerTokens = normalizedNameTokens(ownerName);
    if (leadTokens.length < 2 || ownerTokens.length < 2) return false;
    const first = leadTokens[0];
    const last = leadTokens[leadTokens.length - 1];
    return first !== last && ownerTokens.includes(first) && ownerTokens.includes(last);
  }

  async function lookupOhioProperty(contact) {
    if (!contact.address) return { county: '', propertyNote: 'Review Homeowner | Address missing' };

    const geocodeURL = new URL('https://maps.ohio.gov/arcgis/rest/services/LBRSLocator2023/GeocodeServer/findAddressCandidates');
    geocodeURL.search = new URLSearchParams({
      SingleLine: contact.address,
      f: 'json',
      outFields: '*',
      maxLocations: '1',
      outSR: '4326'
    });
    const geo = await fetchJSON(geocodeURL.href);
    const candidate = geo.candidates?.[0];
    if (!candidate || Number(candidate.score || 0) < 80) {
      return { county: '', propertyNote: 'Review Homeowner | Ohio address not matched' };
    }

    const geocodeCounty = countyLabel(candidate.attributes?.Subregion);
    const point = candidate.location;
    if (!point || !Number.isFinite(Number(point.x)) || !Number.isFinite(Number(point.y))) {
      return { county: geocodeCounty, propertyNote: `Review Homeowner | ${geocodeCounty} | Map point unavailable` };
    }

    const parcelURL = new URL('https://services2.arcgis.com/MlJ0G8iWUyC7jAmu/arcgis/rest/services/OhioStatewidePacels_full_view/FeatureServer/0/query');
    parcelURL.search = new URLSearchParams({
      geometry: `${point.x},${point.y}`,
      geometryType: 'esriGeometryPoint',
      inSR: '4326',
      spatialRel: 'esriSpatialRelIntersects',
      outFields: 'County,LocalParcelID,StateLUC,SitusAddressAll,MailAddressAll,MailCity,MailState,MailZip,CAMADataSite',
      returnGeometry: 'false',
      f: 'json'
    });
    const parcelData = await fetchJSON(parcelURL.href, 20000);
    const parcel = parcelData.features?.[0]?.attributes;
    if (!parcel) {
      return { county: geocodeCounty, propertyNote: `Review Homeowner | ${geocodeCounty} | No parcel match` };
    }

    const county = countyLabel(parcel.County || candidate.attributes?.Subregion);
    const situs = clean(parcel.SitusAddressAll);
    const auditorUrl = clean(parcel.CAMADataSite);
    const addressMatch = !!situs && samePropertyAddress(contact.street || contact.address, situs);
    let ownerName = '';
    let ownerLookupError = '';

    if (auditorUrl) {
      try {
        const auditorHTML = await fetchAuditorHTML(auditorUrl);
        ownerName = extractAuditorOwnerName(auditorHTML);
        if (!ownerName) ownerLookupError = 'Owner name not found on auditor page';
      } catch (err) {
        if (stopped) throw err;
        ownerLookupError = err.message || 'Owner lookup unavailable';
      }
    } else {
      ownerLookupError = 'Auditor URL unavailable';
    }

    const ownerMatch = !!ownerName && ownerNameMatches(contact.leadName, ownerName);
    let propertyNote;
    if (ownerMatch && addressMatch) {
      propertyNote = `Likely Homeowner | ${county} | Owner name matched`;
    } else if (!ownerName) {
      propertyNote = `Review Homeowner | ${county} | ${ownerLookupError || 'Owner name unavailable'}`;
    } else if (!ownerMatch) {
      propertyNote = `Review Homeowner | ${county} | Owner name mismatch`;
    } else {
      propertyNote = `Review Homeowner | ${county} | Property address mismatch`;
    }

    return {
      county,
      propertyNote,
      parcelId: clean(parcel.LocalParcelID),
      auditorUrl,
      ownerName,
      ownerMatch,
      addressMatch
    };
  }

  async function enrichContacts(leads, label = '') {
    for (let offset = 0; offset < leads.length; offset += 3) {
      if (stopped) throw new Error('Stopped by user.');
      const batch = leads.slice(offset, offset + 3);
      setStatus(`${label}: reading contacts and checking Ohio parcel and owner records ${Math.min(offset + 3, leads.length)}/${leads.length} on this page · ${detailIssues.length} issues…`);
      const results = await Promise.all(batch.map(async lead => {
        if (detailsDisabled) {
          lead.address = ''; lead.email = ''; lead.phone = ''; lead.dob = '';
          lead.propertyNote = 'Review Homeowner | Contact lookup unavailable';
          detailIssues.push(`${lead.account} | ${lead.name}: detail lookup skipped after repeated failures.`);
          return false;
        }
        try {
          const key = detailURL(lead);
          if (!contactCache.has(key)) contactCache.set(key, loadContact(lead));
          const contact = await contactCache.get(key);
          Object.assign(lead, contact);
          try {
            Object.assign(lead, await lookupOhioProperty({ ...contact, leadName: lead.name }));
          } catch (propertyError) {
            lead.propertyNote = 'Review Homeowner | Ohio property lookup unavailable';
            detailIssues.push(`${lead.account} | ${lead.name}: Ohio property check failed: ${propertyError.message}`);
          }
          if (contact.missingFields.length) detailIssues.push(`${lead.name}: fields not recognized: ${contact.missingFields.join(', ')}. Check Test One Lead.`);
          return true;
        } catch (err) {
          lead.address = ''; lead.email = ''; lead.phone = ''; lead.dob = '';
          lead.propertyNote = 'Review Homeowner | Contact lookup failed';
          detailIssues.push(`${lead.account} | ${lead.name} | ID ${lead.id || 'unknown'}: ${err.message}`);
          return false;
        }
      }));
      if (stopped) throw new Error('Stopped by user.');
      for (const ok of results) consecutiveFailures = ok ? 0 : consecutiveFailures + 1;
      // Do not wait through hundreds of failures if the session/endpoint is unavailable.
      if (consecutiveFailures >= 6) detailsDisabled = true;
      $('#tx-issues').textContent = detailIssues.join('\n');
      $('#tx-issues').style.display = detailIssues.length ? 'block' : 'none';
    }
    await enrichSources(leads);
  }

  async function scrapeThisPage(cfg, map) {
    await waitForPipelineLoaded();
    const initial = pageInfo();
    const rows = cardRows().map((lead,index)=>({...lead, account:cfg.account, page:initial.page,index}));
    // Snapshot this page only. Never call either pagination arrow in this path.
    for (const lead of rows) map.set(lead.id || lead.name,lead);
    await enrichContacts(rows, 'Test page '+initial.page);
    if (pageInfo()?.page !== initial.page || currentFilter() !== cfg.filter) throw Error('Page or filter changed during the test.');
    return rows.length;
  }

  // Prevent contact values from becoming spreadsheet formulas when pasted/imported.
  const sheetCell = value => /^[=+@-]/.test(String(value)) ? "'" + value : value;

  const launcher = document.createElement('button');
  launcher.id = 'tritox-ann-export-launcher';
  launcher.type = 'button';
  launcher.textContent = 'Scrape Ann Leads';
  launcher.style.cssText = 'position:fixed;left:335px;top:18px;z-index:2147483647;border:0;border-radius:8px;padding:10px 16px;background:#245be0;color:#fff;font:bold 14px Arial;cursor:pointer;box-shadow:0 2px 8px #0002';
  document.body.appendChild(launcher);

  const panel = document.createElement('section');
  panel.id = 'tritox-ann-export-panel';
  panel.style.cssText = 'display:none;position:fixed;right:16px;top:75px;width:390px;max-height:86vh;overflow:auto;z-index:2147483647;background:#fff;color:#172b4d;border:2px solid #245be0;border-radius:12px;padding:16px;box-shadow:0 6px 30px #0004;font:14px/1.45 Arial';
  panel.innerHTML = `
    <div id="tx-drag-handle" title="Drag to move this panel" style="font-weight:700;font-size:16px;margin:-4px -4px 8px;padding:8px 4px;cursor:move;user-select:none;touch-action:none;border-bottom:1px solid #e2e8f0">Tritox · Ann Lead Export <span style="font-size:11px;font-weight:400;color:#718096;margin-left:6px">(drag to move)</span></div>
    <div style="font-size:12px;color:#596b86;margin-bottom:12px">1 New Personal Leads · New stage · Selected filter</div>
    <label>Date for Sheet A<br><input id="tx-date" type="date" style="width:100%;padding:7px;box-sizing:border-box;margin-top:4px"></label>
    <div style="margin:12px 0;padding:10px;background:#f3f6fc;border-radius:8px;font-size:12px">
      Current Page processes only the visible New-stage page (including cards below the scroll). Current Page to End processes this page and all later pages in the selected filter; earlier pages are skipped. This scraper only reads lead and Ohio parcel details; it does not open leads or change notes or tags.
    </div>
    <div style="display:flex;gap:8px;flex-wrap:wrap">
      <button id="tx-page" type="button">Scrape Current Page</button>
      <button id="tx-test" type="button">Preview One Lead (read only)</button>
      <button id="tx-start" type="button">Scrape Current Page to End</button>
      <button id="tx-stop" type="button" disabled>Stop</button>
      <button id="tx-close" type="button">Close</button>
    </div>
    <p id="tx-status" style="min-height:42px;color:#245be0">Ready.</p>
    <div style="display:flex;gap:8px;flex-wrap:wrap">
      <button id="tx-copy" type="button" disabled>Copy for Sheet</button>
      <button id="tx-csv" type="button" disabled>Download CSV</button>
    </div>
    <pre id="tx-issues" style="display:none;white-space:pre-wrap;max-height:160px;overflow:auto;color:#a23420;font-size:11px"></pre>
    <textarea id="tx-output" readonly rows="5" style="display:none;width:100%;box-sizing:border-box;margin-top:10px"></textarea>
    <small style="display:block;margin-top:10px;color:#596b86">Output is 18 columns: A = Date, D = Lead, J = Ohio property note, K = Account, L = Address, M = Email, N = Phone, O = DOB, P = County Auditor Link, Q = Property Owner Name, R = Lead Source. “Likely Homeowner” requires the lead name and property owner name to match, plus a matching property address.</small>
  `;
  document.body.appendChild(panel);

  // Allow the panel to be repositioned by dragging its title bar.
  const dragHandle = panel.querySelector('#tx-drag-handle');
  let panelDrag = null;
  dragHandle.addEventListener('pointerdown', (event) => {
    if (event.button !== 0) return;
    const rect = panel.getBoundingClientRect();
    panelDrag = {
      pointerId: event.pointerId,
      offsetX: event.clientX - rect.left,
      offsetY: event.clientY - rect.top
    };
    panel.style.left = `${rect.left}px`;
    panel.style.top = `${rect.top}px`;
    panel.style.right = 'auto';
    panel.style.bottom = 'auto';
    dragHandle.setPointerCapture(event.pointerId);
    event.preventDefault();
  });
  dragHandle.addEventListener('pointermove', (event) => {
    if (!panelDrag || event.pointerId !== panelDrag.pointerId) return;
    const maxLeft = Math.max(0, window.innerWidth - panel.offsetWidth);
    const maxTop = Math.max(0, window.innerHeight - Math.min(panel.offsetHeight, window.innerHeight));
    const left = Math.min(maxLeft, Math.max(0, event.clientX - panelDrag.offsetX));
    const top = Math.min(maxTop, Math.max(0, event.clientY - panelDrag.offsetY));
    panel.style.left = `${left}px`;
    panel.style.top = `${top}px`;
  });
  const stopPanelDrag = (event) => {
    if (panelDrag && event.pointerId === panelDrag.pointerId) panelDrag = null;
  };
  dragHandle.addEventListener('pointerup', stopPanelDrag);
  dragHandle.addEventListener('pointercancel', stopPanelDrag);

  launcher.onclick = () => {
    panel.style.display = panel.style.display === 'none' ? 'block' : 'none';
  };

  const $ = (s) => panel.querySelector(s);
  const today = new Date();
  $('#tx-date').value = `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`;

  let running = false;
  let stopped = false;
  let exportRows = [];
  let detailIssues = [];
  let contactCache = new Map();
  let consecutiveFailures = 0;
  let detailsDisabled = false;

  function setStatus(text) {
    $('#tx-status').textContent = text;
  }

  $('#tx-close').onclick = () => { panel.style.display = 'none'; };
  $('#tx-stop').onclick = () => { stopped = true; setStatus('Stopping…'); };

  function makeExportRows(map) {
    const [y, m, d] = $('#tx-date').value.split('-');
    return [...map.values()].sort((a,b) => a.page - b.page || a.index - b.index).map(lead => [
      `${m}/${d}/${y}`, '', '', lead.name, '', '', '', '', '', lead.propertyNote || 'Review Homeowner', 'Ann',
      lead.address || '', lead.email || '', lead.phone || '', lead.dob || '', lead.auditorUrl || '', lead.ownerName || '', lead.leadSource || ''
    ].map(sheetCell));
  }

  $('#tx-test').onclick = async () => {
    if (running) return;
    if (!workflowIsCorrect()) { setStatus('Open Ann’s 1 New Personal Leads pipeline first.'); return; }
    const lead = cardRows()[0];
    if (!lead) { setStatus('No lead on this page to test.'); return; }
    running = true; stopped = false;
    $('#tx-start').disabled = true; $('#tx-test').disabled = true; $('#tx-stop').disabled = false;
    setStatus('Testing the first lead on the current page…');
    try {
      const result = await loadContact(lead);
      if (!result.leadSource) {
        try { result.leadSource = await loadLeadSource(lead); }
        finally { document.querySelector('#notePanel .az-dock__dim')?.click(); }
      }
      let property;
      try { property = await lookupOhioProperty({ ...result, leadName: lead.name }); }
      catch (err) { property = { county: '', propertyNote: `Review Homeowner | Lookup failed: ${err.message}` }; }
      const out = $('#tx-output');
      out.value = `${lead.name}\nLead Source: ${result.leadSource || '(not available)'}\nEmail: ${result.email || '(blank)'}\nPhone: ${result.phone || '(blank)'}\nDOB: ${result.dob || '(blank)'}\nAddress: ${result.address || '(blank)'}\nCounty: ${property.county || '(not found)'}\nProperty check: ${property.propertyNote}\nProperty Owner: ${property.ownerName || '(not found)'}\nOwner name match: ${property.ownerMatch ? 'Yes' : 'No'}\nProperty address match: ${property.addressMatch ? 'Yes' : 'No'}\nCounty Auditor: ${property.auditorUrl || '(not available)'}`;
      out.style.display = 'block';
      setStatus(result.missingFields.length ? `Needs checking: ${result.missingFields.join(', ')} fields were not found. Please share this result.` : 'Test loaded. Compare these values with the lead, then click Scrape Ann Leads.');
    } catch(err) { setStatus(`Test failed: ${err.message}`); }
    finally { running = false; $('#tx-start').disabled = false; $('#tx-test').disabled = false; $('#tx-stop').disabled = true; }
  };

  async function runCombined(thisPage) {
    if (running) return;
    if (!workflowIsCorrect()) {
      setStatus('Open Ann’s 1 New Personal Leads pipeline first.');
      return;
    }
    if (!$('#tx-date').value) {
      setStatus('Choose the sheet date first.');
      return;
    }

    running = true;
    stopped = false;
    detailIssues = [];
    contactCache.clear();
    consecutiveFailures = 0;
    detailsDisabled = false;
    exportRows = [];
    $('#tx-start').disabled = true;
    $('#tx-test').disabled = true;
    $('#tx-stop').disabled = false;
    $('#tx-copy').disabled = true;
    $('#tx-csv').disabled = true;
    $('#tx-output').style.display = 'none';
    $('#tx-issues').style.display = 'none';

    $('#tx-page').disabled = true;
    const globalMap = new Map();
    try {
      const summaries = [];

      const cfg = { filter: currentFilter(), account: 'Ann' };
      const count = await (thisPage ? scrapeThisPage(cfg, globalMap) : scrapeCurrentFilter(cfg, globalMap));
      summaries.push(`${cfg.filter}: ${count}`);

      exportRows = makeExportRows(globalMap);

      setStatus(`Complete: ${exportRows.length} rows ready. ${detailIssues.length} detail issues (listed below); unavailable fields are blank.${detailsDisabled ? " Contact lookup disabled after repeated failures." : ""} ${summaries.join(' · ')}`);
      $('#tx-copy').disabled = exportRows.length === 0;
      $('#tx-csv').disabled = exportRows.length === 0;
    } catch (err) {
      exportRows = makeExportRows(globalMap);
      setStatus(`Stopped: ${err.message} ${exportRows.length} collected rows available as a partial export.`);
    } finally {
      running = false;
      $('#tx-page').disabled = false;
      $('#tx-issues').textContent = detailIssues.join('\n');
      $('#tx-issues').style.display = 'block';
      $('#tx-start').disabled = false;
      $('#tx-test').disabled = false;
      $('#tx-copy').disabled = exportRows.length === 0;
      $('#tx-csv').disabled = exportRows.length === 0;
      $('#tx-stop').disabled = true;
    }
  };

  $('#tx-page').onclick = () => runCombined(true);
  $('#tx-start').onclick = () => runCombined(false);

  $('#tx-copy').onclick = async () => {
    const text = exportRows.map((row) => row.join('\t')).join('\n');
    try {
      await navigator.clipboard.writeText(text);
      setStatus(`Copied ${exportRows.length} rows. Paste into column A of an empty row.`);
    } catch (_) {
      const out = $('#tx-output');
      out.value = text;
      out.style.display = 'block';
      out.focus();
      out.select();
      setStatus('Output selected. Press Ctrl+C, then paste into column A.');
    }
  };

  $('#tx-csv').onclick = () => {
    const headers = ['Date', '', '', 'Lead', '', '', '', '', '', 'Notes', 'Account', 'Address', 'Email', 'Phone', 'DOB', 'County Auditor Link', 'Property Owner Name', 'Lead Source'];
    const csv = [headers, ...exportRows]
      .map((row) => row.map((v) => `"${String(v).replace(/"/g, '""')}"`).join(','))
      .join('\r\n');
    const blob = new Blob(['\uFEFF' + csv], { type: 'text/csv;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `Tritox-Ann-Leads-${$('#tx-date').value}.csv`;
    a.click();
    setTimeout(() => URL.revokeObjectURL(url), 10000);
  };
})();
