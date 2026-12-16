---
layout: archive
title: "Talks and presentations"
permalink: /talks/
author_profile: true
---

{% include custom-styles.html %}

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.css">

<div id="talkmap"></div>
<div class="map-legend">
  <span><i class="dot dot--talk"></i> Invited talks</span>
  <span><i class="dot dot--conf"></i> Conferences</span>
  <span><i class="dot dot--edu"></i> Education</span>
</div>

<article class="talk-card">
  <div class="talk-card__photo"><img src="/images/talks/groningen.jpg" alt="Groningen, Netherlands"></div>
  <div class="talk-card__body">
    <h2 class="talk-card__title">This Looks Real but is it True? What AI-Generated Images Still Get Wrong About the World</h2>
    <div class="talk-meta">
      <span class="pill">4 Dec 2026</span>
      <span class="talk-venue">University of Groningen</span>
    </div>
    <div class="talk-loc">Groningen, Netherlands</div>
    <div class="talk-links">
      <a class="chip" href="https://www.rug.nl/jantina-tammes-school/calendar/2026/seeing-is-no-longer-believing-261204">🔗 Event page</a>
    </div>
  </div>
</article>

<article class="talk-card">
  <div class="talk-card__photo"><img src="/images/talks/linkoping.jpg" alt="Linköping, Sweden"></div>
  <div class="talk-card__body">
    <h2 class="talk-card__title">Is this Chart Lying to me? Detecting and Countering Misleading Charts with AI</h2>
    <div class="talk-meta">
      <span class="pill">28 Aug 2026</span>
      <span class="talk-venue">Linköping University</span>
    </div>
    <div class="talk-loc">Linköping, Sweden</div>
    <div class="talk-links"></div>
  </div>
</article>

<article class="talk-card">
  <div class="talk-card__photo"><img src="/images/talks/london.jpg" alt="London, United Kingdom"></div>
  <div class="talk-card__body">
    <h2 class="talk-card__title">Is this Chart Lying to me? Detecting and Countering Misleading Charts with AI</h2>
    <div class="talk-meta">
      <span class="pill">5 Feb 2026</span>
      <span class="talk-venue">Alan Turing Institute</span>
    </div>
    <div class="talk-loc">London, United Kingdom</div>
    <div class="talk-links">
      <a class="chip" href="https://digitalmediasig.github.io/seminars2025/">🔗 Seminar page</a>
    </div>
  </div>
</article>

<article class="talk-card">
  <div class="talk-card__photo"><img src="/images/talks/leuven.jpg" alt="Leuven, Belgium"></div>
  <div class="talk-card__body">
    <h2 class="talk-card__title">Understanding and Correcting Selection Biases in the Sentiments Derived from Flemish Tweets</h2>
    <div class="talk-meta">
      <span class="pill">24 May 2022</span>
      <span class="talk-venue">Statistics Flanders</span>
    </div>
    <div class="talk-loc">Leuven, Belgium</div>
    <div class="talk-links">
      <a class="chip" href="https://www.vlaanderen.be/statistiek-vlaanderen/sv-seminarie-data-science-voor-openbare-statistieken-onderzoeksresultaten-academische-samenwerking">🔗 Seminar page</a>
    </div>
  </div>
</article>

<script src="https://cdnjs.cloudflare.com/ajax/libs/leaflet/1.9.4/leaflet.min.js"></script>
<script>
(function(){
  if (typeof L === 'undefined') { return; }
  var places = [
    /* Invited talks */
    {t:'talk', name:'University of Groningen', sub:'Invited talk · Dec 2026', lat:53.2194, lon:6.5665},
    {t:'talk', name:'Linköping University', sub:'Invited talk · Aug 2026', lat:58.4109, lon:15.6216},
    {t:'talk', name:'Alan Turing Institute, London', sub:'Invited talk · Feb 2026', lat:51.5299, lon:-0.1276},
    {t:'talk', name:'Statistics Flanders, Leuven', sub:'Invited talk · May 2022', lat:50.8798, lon:4.7005},
    /* Conferences */
    {t:'conf', name:'ACL 2026 — San Diego', sub:'Conference', lat:32.7157, lon:-117.1611},
    {t:'conf', name:'NAACL 2025 — Albuquerque', sub:'Conference', lat:35.0844, lon:-106.6504},
    {t:'conf', name:'EMNLP 2024 — Miami', sub:'Conference', lat:25.7617, lon:-80.1918},
    {t:'conf', name:'EMNLP 2023 — Singapore', sub:'Conference', lat:1.3521, lon:103.8198},
    /* Education */
    {t:'edu', name:'TU Darmstadt', sub:'PhD · 2023–2027', lat:49.8728, lon:8.6512},
    {t:'edu', name:'KU Leuven', sub:'PhD & MSc', lat:50.8778, lon:4.7005},
    {t:'edu', name:'Politecnico di Milano', sub:'Exchange · 2021', lat:45.4781, lon:9.2272},
    {t:'edu', name:'UCLouvain', sub:'BSc · 2017–2020', lat:50.6681, lon:4.6118}
  ];
  var colors = {talk:'#3f7cac', conf:'#c07a3e', edu:'#5a8a5a'};
  var map = L.map('talkmap', {scrollWheelZoom:false});
  L.tileLayer('https://{s}.basemap.cartocdn.com/light_all/{z}/{x}/{y}{r}.png', {
    maxZoom:19, subdomains:'abcd', attribution:'© OpenStreetMap contributors, © CARTO'
  }).addTo(map);
  var bounds = [];
  places.forEach(function(p){
    var m = L.circleMarker([p.lat, p.lon], {radius:7, color:'#fff', weight:2, fillColor:colors[p.t], fillOpacity:0.95}).addTo(map);
    m.bindPopup('<strong>' + p.name + '</strong><br>' + p.sub);
    bounds.push([p.lat, p.lon]);
  });
  map.fitBounds(bounds, {padding:[30,30]});
})();
</script>
