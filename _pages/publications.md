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
  <div class="pubs-chart-wrap">
    <h2 class="pubs-sum-title">Papers over time</h2>
    <p class="pubs-sum-note">One dot per paper, coloured by theme. Bigger dots have more citations. Click a dot to jump to the paper, or a year to filter the list.</p>
    <div class="pubs-chart" id="sum-chart"></div>
  </div>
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
    ['coding', 'Coding Agents', 'Code generation, code chat'],
    ['review', 'Agentic Code Review', 'Reviewing code and changes'],
    ['vuln', 'Agentic Software Vulnerability & Quality', 'Vulnerabilities, defects and software quality'],
    ['testing', 'Agentic Software Testing', 'Test generation and fuzzing'],
    ['aisec', 'AI Security', 'Guardrails, jailbreaks and data exposure'],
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
  var state = { kind: 'all', stage: 'all', venue: 'all', year: 'all', agenda: 'all' };
  var COLORS = { coding: '#2747D8', review: '#0F9D8A', vuln: '#D9480F', testing: '#7048E8', aisec: '#C2255C', xai: '#C98A00', responsible: '#2B8A3E', other: '#7A8394' };
  var AGENDA_NAME = { specify: 'Specify', generate: 'Generate', verify: 'Verify', govern: 'Govern' };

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
    var nm = el('span', 'pubs-theme-name');
    var dot = el('span', 'pubs-theme-dot');
    dot.style.background = COLORS[s[0]] || '#7A8394';
    nm.appendChild(dot);
    nm.appendChild(document.createTextNode(s[1]));
    head.appendChild(nm);
    head.appendChild(el('span', 'pubs-theme-q', s[2]));
    var bar = el('span', 'pubs-theme-bar');
    var fill = el('i');
    fill.style.width = Math.max(4, Math.round(n / maxStage * 100)) + '%';
    fill.style.background = COLORS[s[0]] || '';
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
               (state.year === 'all' || c.dataset.year === state.year) &&
               (state.agenda === 'all' || c.dataset.agenda === state.agenda) &&
               (!term || c.textContent.toLowerCase().indexOf(term) !== -1);
      c._ok = ok;
      (c.closest('li') || c).hidden = !ok;
      if (ok) shown++;
    });
    document.querySelectorAll('.pubs-year').forEach(function (s) {
      s.hidden = Array.prototype.every.call(s.querySelectorAll('.pub'), function (c) { return (c.closest('li') || c).hidden; });
    });
    var filtering = term || state.kind !== 'all' || state.stage !== 'all' || state.venue !== 'all' || state.year !== 'all' || state.agenda !== 'all';
    count.textContent = filtering ? shown + ' of ' + total + ' papers' : total + ' papers';
    empty.hidden = shown !== 0;
    updateChart();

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
    [['stage', state.stage === 'all' ? null : 'Theme: ' + STAGE_NAME[state.stage]], ['venue', state.venue === 'all' ? null : 'Venue: ' + state.venue], ['year', state.year === 'all' ? null : 'Year: ' + state.year], ['agenda', state.agenda === 'all' ? null : 'Agenda: ' + (AGENDA_NAME[state.agenda] || state.agenda)]].forEach(function (f) {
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
      clear.addEventListener('click', function () { state.kind = state.stage = state.venue = state.year = state.agenda = 'all'; q.value = ''; apply(); });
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

  // ---- chart: one dot per paper ----
  var SVGNS = 'http://www.w3.org/2000/svg';
  var chartDots = [], yearLabels = [];
  function svgEl(name, attrs) { var n = document.createElementNS(SVGNS, name); for (var k in attrs) n.setAttribute(k, attrs[k]); return n; }
  function radius(c) { var n = parseInt(c.dataset.cites, 10) || 0; return 3.5 + 7.5 * Math.min(1, Math.sqrt(n / 450)); }
  function goTo(card) {
    if (!card._ok) { state.kind = state.stage = state.venue = state.year = state.agenda = 'all'; q.value = ''; apply(); }
    card.scrollIntoView({ behavior: 'smooth', block: 'center' });
    card.classList.remove('pub-flash'); void card.offsetWidth; card.classList.add('pub-flash');
  }
  (function buildChart() {
    var box = document.getElementById('sum-chart');
    var byYear = {};
    cards.forEach(function (c) { (byYear[c.dataset.year] = byYear[c.dataset.year] || []).push(c); });
    var ys = Object.keys(byYear).map(Number).sort(function (a, b) { return a - b; });
    var colW = 64, padX = 16, padT = 12, axisH = 34, gap = 2, lane = 11;
    var items = [], maxH = 0;
    ys.forEach(function (y, i) {
      var list = byYear[y].slice().sort(function (a, b) { return (parseInt(b.dataset.cites, 10) || 0) - (parseInt(a.dataset.cites, 10) || 0); });
      var h = [0, 0], cx = padX + colW * i + colW / 2;
      list.forEach(function (c) {
        var r = radius(c), l = h[0] <= h[1] ? 0 : 1;
        items.push({ card: c, cx: cx + (l ? lane : -lane), top: h[l], r: r, year: y });
        h[l] += 2 * r + gap;
      });
      maxH = Math.max(maxH, h[0], h[1]);
    });
    var W = padX * 2 + colW * ys.length, H = padT + maxH + axisH;
    var svg = svgEl('svg', { viewBox: '0 0 ' + W + ' ' + H, role: 'img', 'aria-label': 'Papers by year, one dot per paper' });
    var base = H - axisH;
    svg.appendChild(svgEl('line', { x1: padX, x2: W - padX, y1: base + 4, y2: base + 4, 'class': 'pubs-axis' }));
    items.forEach(function (it) {
      var c = it.card;
      var theme = (c.dataset.themes.split(/\s+/)[0]) || 'other';
      var d = svgEl('circle', { cx: it.cx, cy: base - it.top - it.r, r: it.r, fill: COLORS[theme] || COLORS.other, 'class': 'pubs-dot', tabindex: 0, role: 'button' });
      var ttl = c.querySelector('.pub-title');
      var cites = parseInt(c.dataset.cites, 10) || 0;
      var tt = svgEl('title', {});
      tt.textContent = (ttl ? ttl.textContent.trim() : '') + ' (' + c.dataset.venue + ' ' + c.dataset.year + ')' + (cites ? ' · ' + cites + ' citations' : '');
      d.appendChild(tt);
      d.addEventListener('click', function () { goTo(c); });
      d.addEventListener('keydown', function (e) { if (e.key === 'Enter' || e.key === ' ') { e.preventDefault(); goTo(c); } });
      svg.appendChild(d);
      chartDots.push({ el: d, card: c });
    });
    ys.forEach(function (y, i) {
      var t = svgEl('text', { x: padX + colW * i + colW / 2, y: H - 10, 'text-anchor': 'middle', 'class': 'pubs-year-label' });
      t.textContent = String(y);
      t.addEventListener('click', function () { toggle('year', String(y), true); });
      svg.appendChild(t);
      yearLabels.push({ el: t, year: String(y) });
    });
    box.appendChild(svg);
  })();
  function updateChart() {
    chartDots.forEach(function (d) { d.el.classList.toggle('is-dim', !d.card._ok); });
    yearLabels.forEach(function (l) { l.el.classList.toggle('is-on', l.year === state.year); });
  }

  // ---- filters from the URL, e.g. /publications/?agenda=verify ----
  var params = new URLSearchParams(window.location.search), fromUrl = false;
  ['agenda', 'venue', 'year', 'kind'].forEach(function (k) { if (params.get(k)) { state[k] = params.get(k); fromUrl = true; } });
  if (params.get('theme')) { state.stage = params.get('theme'); fromUrl = true; }
  if (params.get('q')) { q.value = params.get('q'); fromUrl = true; }
  apply();
  if (fromUrl) document.getElementById('pubs-bar').scrollIntoView();
})();
</script>

</section>
