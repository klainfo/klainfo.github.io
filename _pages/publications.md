---
layout: section
permalink: /publications/
title: publications
description: Peer-reviewed publications on agentic software engineering, AI for software security and trustworthy AI for software engineering.
eyebrow: Publications
heading: Research that ships
lead: "Peer-reviewed papers on agentic software engineering and the trustworthy AI for software engineering it builds on."
years: [2030, 2029, 2028, 2027, 2026, 2025, 2024, 2023, 2022, 2021, 2020, 2019, 2018, 2017, 2016, 2015, 2014, 2013, 2012, 2011, 2010]
nav: true
nav_order: 4
---

<section class="pubs">

<div class="pubs-summary">
<div class="home-wrap pubs-sum-stack">
  <div class="pubs-stats" id="sum-stats"></div>
  <div class="pubs-sum-grid">
    <div>
      <h2 class="pubs-sum-title">By theme</h2>
      <p class="pubs-sum-note">Our research agenda. A paper can belong to more than one theme. Select a theme to filter the list.</p>
      <div class="pubs-themes" id="sum-themes"></div>
    </div>
    <div>
      <h2 class="pubs-sum-title">By venue</h2>
      <p class="pubs-sum-note">Where the work is published. Select a venue to filter the list.</p>
      <div class="pubs-venues" id="sum-venues"></div>
    </div>
  </div>
</div>
</div>

<div class="home-wrap pubs-listwrap">

<div class="pubs-bar" id="pubs-bar" role="search">
  <div class="pubs-row">
    <label class="pubs-search"><span class="sr-only">Search publications</span><input id="pubs-q" type="search" placeholder="Search by title, author, venue or year" autocomplete="off"></label>
    <div class="pubs-seg" role="group" aria-label="Publication type">
      <button type="button" class="pubs-chip is-on" data-kind="all">All</button>
      <button type="button" class="pubs-chip" data-kind="conference">Conference</button>
      <button type="button" class="pubs-chip" data-kind="journal">Journal</button>
    </div>
    <div class="pubs-count" id="pubs-count" aria-live="polite"></div>
  </div>
  <div class="pubs-row pubs-active" id="pubs-active" hidden></div>
  <div class="pubs-row pubs-years" id="pubs-yearlinks" aria-label="Jump to year">
  </div>
</div>

<div id="pubs-years">
{%- for y in page.years %}
<section class="pubs-year" id="y{{ y }}" data-year="{{ y }}">
<h2 class="pubs-year-title">{{ y }}</h2>
<div class="pubs-list">
{% bibliography -f papers -T bib_card -q @*[year={{ y }}]* %}
</div>
</section>
{%- endfor %}
</div>

<p class="pubs-empty" id="pubs-empty" hidden>No publications match these filters.</p>
</div>

<script>
(function () {
  var STAGES = [
    ['coding', 'Coding Agents', 'Code generation and completion'],
    ['review', 'Agentic Code Review', 'Reviewing code and changes'],
    ['vuln', 'Agentic Vulnerability', 'Detecting and repairing vulnerabilities'],
    ['testing', 'Agentic Software Testing', 'Test generation and fuzzing'],
    ['chat', 'Agentic Code Chat', 'Conversational coding assistants'],
    ['aisec', 'AI Security', 'Guardrails, jailbreaks and data exposure'],
    ['defect', 'Defect Prediction & Quality', 'Predicting where bugs are'],
    ['xai', 'Explainable AI for SE', 'Making models explain themselves'],
    ['responsible', 'Responsible AI & Governance', 'Ethics, fairness and MLOps'],
    ['other', 'Education & Other', 'Teaching, health, space and community']
  ];
  var STAGE_NAME = {};
  STAGES.forEach(function (s) { STAGE_NAME[s[0]] = s[1]; });

  var q = document.getElementById('pubs-q');
  var count = document.getElementById('pubs-count');
  var empty = document.getElementById('pubs-empty');
  var active = document.getElementById('pubs-active');
  var cards = Array.prototype.slice.call(document.querySelectorAll('#pubs-years .pub'));
  var total = cards.length;
  var state = { kind: 'all', stage: 'all', venue: 'all' };

  function el(tag, cls, text) {
    var n = document.createElement(tag);
    if (cls) n.className = cls;
    if (text !== undefined) n.textContent = text;
    return n;
  }

  // ---- years: drop empty sections, build jump links from the bib ----
  var yearLinks = document.getElementById('pubs-yearlinks');
  document.querySelectorAll('#pubs-years .pubs-year').forEach(function (s) {
    if (!s.querySelector('.pub')) { s.remove(); return; }
    var a = el('a', '', s.dataset.year);
    a.href = '#' + s.id;
    yearLinks.appendChild(a);
  });
  cards = Array.prototype.slice.call(document.querySelectorAll('#pubs-years .pub'));
  total = cards.length;

  // ---- counts ----
  var byStage = {}, byVenue = {}, byKind = { conference: 0, journal: 0 }, cites = 0;
  cards.forEach(function (c) {
    c.dataset.themes.split(/\s+/).forEach(function (th) { if (th) byStage[th] = (byStage[th] || 0) + 1; });
    byVenue[c.dataset.venue] = (byVenue[c.dataset.venue] || 0) + 1;
    byKind[c.dataset.kind] = (byKind[c.dataset.kind] || 0) + 1;
    cites += parseInt(c.dataset.cites, 10) || 0;
  });

  // ---- summary: stat tiles ----
  var stats = document.getElementById('sum-stats');
  [[total, 'peer-reviewed papers'], [byKind.conference, 'conference papers'], [byKind.journal, 'journal articles'], [cites.toLocaleString('en-US'), 'citations (OpenAlex)']].forEach(function (s) {
    var t = el('div', 'pubs-stat');
    t.appendChild(el('div', 'pubs-stat-value', String(s[0])));
    t.appendChild(el('div', 'pubs-stat-label', s[1]));
    stats.appendChild(t);
  });

  // ---- summary: themes ----
  var themesBox = document.getElementById('sum-themes');
  var maxStage = 0;
  STAGES.forEach(function (s) { if ((byStage[s[0]] || 0) > maxStage) maxStage = byStage[s[0]]; });
  STAGES.forEach(function (s) {
    var n = byStage[s[0]] || 0;
    if (!n) return;
    var b = el('button', 'pubs-theme');
    b.type = 'button';
    b.dataset.stage = s[0];
    var head = el('span', 'pubs-theme-head');
    head.appendChild(el('span', 'pubs-theme-name', s[1]));
    head.appendChild(el('span', 'pubs-theme-q', s[2]));
    var bar = el('span', 'pubs-theme-bar');
    var fill = el('i');
    fill.style.width = Math.max(4, Math.round(n / maxStage * 100)) + '%';
    bar.appendChild(fill);
    b.appendChild(head);
    b.appendChild(bar);
    b.appendChild(el('span', 'pubs-theme-n', String(n)));
    b.addEventListener('click', function () { toggle('stage', s[0], true); });
    themesBox.appendChild(b);
  });

  // ---- summary: venues ----
  var venuesBox = document.getElementById('sum-venues');
  var venues = Object.keys(byVenue).sort(function (a, b) { return byVenue[b] - byVenue[a] || a.localeCompare(b); });
  var top = venues.filter(function (v) { return byVenue[v] >= 2; }).slice(0, 16);
  top.forEach(function (v) {
    var b = el('button', 'pubs-venue');
    b.type = 'button';
    b.dataset.venue = v;
    b.appendChild(el('span', 'pubs-venue-name', v));
    b.appendChild(el('span', 'pubs-venue-n', String(byVenue[v])));
    b.addEventListener('click', function () { toggle('venue', v, true); });
    venuesBox.appendChild(b);
  });
  var rest = venues.filter(function (v) { return top.indexOf(v) === -1; });
  if (rest.length) {
    var restPapers = rest.reduce(function (a, v) { return a + byVenue[v]; }, 0);
    venuesBox.appendChild(el('div', 'pubs-venue-rest', '+ ' + restPapers + ' papers across ' + rest.length + ' other venues'));
  }

  // ---- filtering ----
  function toggle(key, value, scroll) {
    state[key] = state[key] === value ? 'all' : value;
    apply();
    if (scroll && state[key] !== 'all') document.getElementById('pubs-bar').scrollIntoView();
  }

  function apply() {
    var term = q.value.trim().toLowerCase();
    var shown = 0;
    cards.forEach(function (c) {
      var ok = (state.kind === 'all' || c.dataset.kind === state.kind) &&
               (state.stage === 'all' || (' ' + c.dataset.themes + ' ').indexOf(' ' + state.stage + ' ') !== -1) &&
               (state.venue === 'all' || c.dataset.venue === state.venue) &&
               (!term || c.textContent.toLowerCase().indexOf(term) !== -1);
      (c.closest('li') || c).hidden = !ok;
      if (ok) shown++;
    });
    document.querySelectorAll('.pubs-year').forEach(function (s) {
      s.hidden = Array.prototype.every.call(s.querySelectorAll('.pub'), function (c) { return (c.closest('li') || c).hidden; });
    });
    var filtering = term || state.kind !== 'all' || state.stage !== 'all' || state.venue !== 'all';
    count.textContent = filtering ? shown + ' of ' + total + ' papers' : total + ' papers';
    empty.hidden = shown !== 0;

    document.querySelectorAll('.pubs-theme').forEach(function (b) {
      var on = b.dataset.stage === state.stage;
      b.classList.toggle('is-on', on);
      b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });
    document.querySelectorAll('.pubs-venue').forEach(function (b) {
      var on = b.dataset.venue === state.venue;
      b.classList.toggle('is-on', on);
      b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });
    document.querySelectorAll('.pubs-seg .pubs-chip').forEach(function (b) {
      var on = b.dataset.kind === state.kind;
      b.classList.toggle('is-on', on);
      b.setAttribute('aria-pressed', on ? 'true' : 'false');
    });

    while (active.firstChild) active.removeChild(active.firstChild);
    var any = false;
    [['stage', state.stage === 'all' ? null : 'Theme: ' + STAGE_NAME[state.stage]], ['venue', state.venue === 'all' ? null : 'Venue: ' + state.venue]].forEach(function (f) {
      if (!f[1]) return;
      any = true;
      var c = el('button', 'pubs-chip is-on', f[1] + '  ×');
      c.type = 'button';
      c.setAttribute('aria-label', 'Remove filter ' + f[1]);
      c.addEventListener('click', function () { state[f[0]] = 'all'; apply(); });
      active.appendChild(c);
    });
    if (filtering) {
      any = true;
      var clear = el('button', 'pubs-clear', 'Clear all filters');
      clear.type = 'button';
      clear.addEventListener('click', function () { state.kind = state.stage = state.venue = 'all'; q.value = ''; apply(); });
      active.appendChild(clear);
    }
    active.hidden = !any;
  }

  document.querySelectorAll('.pubs-seg .pubs-chip').forEach(function (b) {
    b.addEventListener('click', function () { state.kind = b.dataset.kind; apply(); });
  });
  q.addEventListener('input', apply);

  document.addEventListener('click', function (e) {
    var b = e.target.closest('.pub-more');
    if (!b) return;
    var t = b.previousElementSibling;
    var open = b.getAttribute('aria-expanded') === 'true';
    t.hidden = open;
    b.setAttribute('aria-expanded', open ? 'false' : 'true');
    b.textContent = open ? b.dataset.label : 'show fewer';
  });
  document.querySelectorAll('.pub-more').forEach(function (b) { b.dataset.label = b.textContent; });
  apply();
})();
</script>

</section>
