---
layout: post
title: "Snowy Palmer Reservoirs Hike"
date: 2026-12-22 08:00:00 -0700
categories: [hiking, palmer-lake, 50-at-50]
description: "Beautiful Palmer Reservoir hike in the snow."
image: /images/palmer-reservoir/lower-palmer-reservoir-snow-covered.jpg
---

<!-- Featured inline hero image -->
![Lower Palmer Reservoir, snow covered.](/images/palmer-reservoir/frozen-mountain-lake-overcast.jpg)

This week for my 50-hikes-at-50 goal, I headed up to Palmer Lake, and hiked the
lower and upper reservoirs, and did the ice-cave loop.  I enjoyed a beautiful
steady snowfall that had about 2-3 inches of fresh snow when I stared and about
5-6 when I was finished. Stunning views on each section of the hike, and
overall I really enjoyed it.

The parking lot is a paid lot. Today the machine was not operatable, maybe
becuase of the snow or cold, and I was one of only 2 cars there so I figured it
was fine to just park and risk it. The parking lot had room for about 40 cars
or so, and is just along the street angled in.

Starting from the Palmer Lake Reservoir trailhead, head up the main trail and
continue up to the upper reservoir.  Here you will find the ice cave trail
which you can either head up, or circle around on one of the  connecting
trails.  Check your map, in either case.  I'm including a route I took here you
can explore.

- *Map / GPX:* [View route on Wanderer](https://trails.costack.net/trail/YOUR-TRAIL-ID) · [Download GPX](/assets/gpx/palmer-reservoir.gpx)

<figure class="route-card" style="margin: 14px 0; border: 1px solid rgba(128,128,128,0.22); border-radius: 12px; overflow: hidden; background: rgba(128,128,128,0.04);">
  <div id="route-stats" style="display: flex; flex-wrap: wrap; gap: 8px 16px; align-items: center; padding: 10px 14px; font-size: 0.875rem; border-bottom: 1px solid rgba(128,128,128,0.18);">
    <span style="opacity: 0.7;">Loading GPX stats…</span>
  </div>
  <div id="route-map" style="height: 380px; width: 100%;"></div>
</figure>

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
  const routeMap = L.map('route-map', { scrollWheelZoom: false }).setView([39.12, -104.91], 13);

  const topoLayer = L.tileLayer('https://{s}.tile.opentopomap.org/{z}/{x}/{y}.png', {
    maxZoom: 17,
    updateWhenIdle: true,
    keepBuffer: 2,
    attribution: 'Map data: &copy; OpenStreetMap, SRTM | Map style: &copy; OpenTopoMap'
  });

  const osmFallback = L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    maxZoom: 19,
    attribution: '&copy; OpenStreetMap'
  });

  let tileErrors = 0;
  topoLayer.on('tileerror', () => {
    tileErrors += 1;
    if (tileErrors >= 4 && routeMap.hasLayer(topoLayer)) {
      routeMap.removeLayer(topoLayer);
      osmFallback.addTo(routeMap);
    }
  });

  topoLayer.addTo(routeMap);

  fetch('/assets/gpx/palmer-reservoir.gpx')
    .then(r => {
      if (!r.ok) throw new Error('HTTP ' + r.status);
      return r.text();
    })
    .then(xmlText => {
      const doc = new DOMParser().parseFromString(xmlText, 'application/xml');
      let pts = [...doc.querySelectorAll('trkpt')];
      if (!pts.length) pts = [...doc.querySelectorAll('rtept')];

      const coords = pts
        .map(pt => [parseFloat(pt.getAttribute('lat')), parseFloat(pt.getAttribute('lon'))])
        .filter(([lat, lon]) => !Number.isNaN(lat) && !Number.isNaN(lon));

      if (!coords.length) throw new Error('No GPX track/route points found');

      const line = L.polyline(coords, { color: '#2563eb', weight: 3.5, opacity: 0.92 }).addTo(routeMap);
      routeMap.fitBounds(line.getBounds(), { padding: [24, 24] });

      const markerStyle = (stroke, fill) => ({
        radius: 6.5,
        color: '#ffffff',
        weight: 2,
        opacity: 1,
        fillColor: fill,
        fillOpacity: 1
      });

      L.circleMarker(coords[0], markerStyle('#15803d', '#22c55e'))
        .bindPopup('Start / Trailhead')
        .addTo(routeMap);

      L.circleMarker(coords[coords.length - 1], markerStyle('#b91c1c', '#ef4444'))
        .bindPopup('End')
        .addTo(routeMap);

      const eles = pts
        .map(pt => parseFloat(pt.querySelector('ele')?.textContent))
        .filter(Number.isFinite);

      let gainM = 0;
      for (let i = 1; i < eles.length; i++) {
        if (eles[i] > eles[i - 1]) gainM += eles[i] - eles[i - 1];
      }

      let distKm = 0;
      const toRad = d => d * Math.PI / 180;
      for (let i = 1; i < coords.length; i++) {
        const [lat1, lon1] = coords[i - 1];
        const [lat2, lon2] = coords[i];
        const a = Math.sin(toRad(lat2 - lat1) / 2) ** 2 +
          Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(toRad(lon2 - lon1) / 2) ** 2;
        distKm += 2 * 6371 * Math.asin(Math.sqrt(a));
      }

      const mi = (distKm * 0.621371).toFixed(2);
      const gainFt = Math.round(gainM * 3.28084).toLocaleString();

      const pill = (dot, label) =>
        `<span style="display:inline-flex;align-items:center;gap:6px;white-space:nowrap;">` +
        `<span style="width:8px;height:8px;border-radius:999px;background:${dot};display:inline-block;"></span>${label}</span>`;

      document.getElementById('route-stats').innerHTML =
        `${pill('#2563eb', `${mi} mi (${distKm.toFixed(2)} km)`)}` +
        `${pill('#22c55e', `Start`)}` +
        `${pill('#ef4444', `End`)}` +
        `<span style="margin-left:auto;opacity:0.8;">+${gainFt} ft (${Math.round(gainM)} m) GPX gain</span>`;
    })
    .catch(err => console.error('GPX load failed:', err));
</script>

The upper portion of the hike I could have used snowshoes, but the microspikes
were enough for me to continue.  Whatever you choose, make sure you have wool
socks and good footwear. Trekking poles, or a walking stick is recommended
especially on the ice cave trail as there are a number of small steep sections.

Even in the snow the trail was easy to follow, but it does connect to other
forks at various places, so make sure you have your map pulled up when that
happens.

I was very happy I journeyed out in the snow, this was about as perfect of a
snowy hike as I could imagine, and I highly recommend it.

---

### Trail Overview

* **Route:** [Palmer Lake Lower and Upper Reservoir and Ice Cave Loop](https://trails.costack.net/trail/view/@dpb@10.10.0.13/4334d35bf77690b)
* **Distance:** 6.77 km (4.21 mi)
* **Elevation Gain:** 357 m (1,171 ft)
* **Elevation Loss:** 363 m (1,191 ft)
* **Duration:** 2h 12m
* **Difficulty:** Moderate
* **Trailhead:** Palmer Lake Reservoir Trailhead, Palmer Lake, CO

### Route Notes & Conditions
* **Approach:** Hike to the upper reservoir, then find a loop that connects to the ice-caves path.
* **Traction:** Snow/ice bring **microspikes** and trekking poles
* **Views:** Reservoirs, canyon with granite boulders, ice caves, streams

### Photos

<style>
  .photo-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(180px, 1fr));
    gap: 6px;
    margin: 1rem 0 2rem;
  }
  .photo-grid img {
    width: 100%;
    aspect-ratio: 4 / 3;
    object-fit: cover;
    display: block;
    cursor: pointer;
    border-radius: 2px;
    margin: 0;
  }
  .photo-grid img:hover {
    opacity: 0.9;
  }
  #shadowbox {
    display: none;
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.9);
    z-index: 9999;
    align-items: center;
    justify-content: center;
    padding: 20px;
  }
  #shadowbox.open {
    display: flex;
    flex-direction: column;
  }
  #shadowbox img {
    max-width: 90vw;
    max-height: 82vh;
    object-fit: contain;
    margin: 0;
  }
  #sb-caption {
    color: #fff;
    margin-top: 12px;
    font-size: 0.95rem;
    text-align: center;
    max-width: 80vw;
  }
  #shadowbox button {
    position: fixed;
    background: rgba(255, 255, 255, 0.15);
    color: #fff;
    border: none;
    font-size: 2rem;
    line-height: 1;
    padding: 10px 16px;
    cursor: pointer;
    border-radius: 4px;
    user-select: none;
  }
  #shadowbox button:hover {
    background: rgba(255, 255, 255, 0.3);
  }
  #sb-prev { left: 16px; top: 50%; transform: translateY(-50%); }
  #sb-next { right: 16px; top: 50%; transform: translateY(-50%); }
  #sb-close { top: 16px; right: 16px; font-size: 1.5rem !important; padding: 6px 12px !important; }
</style>

<div class="photo-grid" id="palmer-lake-grid">
  <img src="/images/palmer-reservoir/deer-snowy-pine-forest.jpg"
 alt="Three deer resting at the start of the hike">
  <img src="/images/palmer-reservoir/snowy-mountain-trail-forest.jpg"
 alt="Path leading up to the lower reservoir.">
  <img src="/images/palmer-reservoir/snowy-creek-winter-snowfall.jpg"
 alt="Creek inlet in the lower reservoir.">
  <img src="/images/palmer-reservoir/frozen-mountain-lake-overcast.jpg"
 alt="Lower Palmer Reservoir, snow covered.">
  <img src="/images/palmer-reservoir/tall-pine-snowy-trail.jpg"
 alt="This ponderosa pine was particularly pretty.">
  <img src="/images/palmer-reservoir/snowy-forest-path-canopy.jpg"
 alt="Narrow snow-packed forest trail with tall firs and pines">
  <img src="/images/palmer-reservoir/snow-dusted-spruce-tree.jpg"
 alt="This spruce was particularly haunting in the snow.">
  <img src="/images/palmer-reservoir/leaning-snow-pine-trail.jpg"
 alt="Gateway to Narnia!">
  <img src="/images/palmer-reservoir/snowy-forest-ravine-boulders.jpg"
 alt="Plenty of steep snowy trails. Snowshoes would have been helpful.">
  <img src="/images/palmer-reservoir/snow-capped-granite-rock-trees.jpg"
 alt="Massive granite rock formation along the ice-cave path.">
  <img src="/images/palmer-reservoir/snowy-granite-boulder-mountainside.jpg"
 alt="Dramatic views all along the ice-cave trail.">
  <img src="/images/palmer-reservoir/misty-snowy-mountain-valley.jpg"
 alt="Beautiful views back toward palmer lake.">
  <img src="/images/palmer-reservoir/balanced-snowy-granite-boulders.jpg"
 alt="Snow covered granite across the valley from the ice-cave path.">
  <img src="/images/palmer-reservoir/snowy-hike-winter-selfie.jpg"
 alt="Selfie on the way back down.">
</div>
<div id="shadowbox" role="dialog" aria-modal="true" aria-label="Image viewer">
  <button id="sb-close" aria-label="Close">&times;</button>
  <button id="sb-prev" aria-label="Previous image">&#10094;</button>
  <img id="sb-img" src="" alt="">
  <div id="sb-caption"></div>
  <button id="sb-next" aria-label="Next image">&#10095;</button>
</div>

<script>
  (function () {
    const imgs = Array.from(document.querySelectorAll('#palmer-lake-grid img'));
    const sb = document.getElementById('shadowbox');
    const sbImg = document.getElementById('sb-img');
    const sbCaption = document.getElementById('sb-caption');
    const btnPrev = document.getElementById('sb-prev');
    const btnNext = document.getElementById('sb-next');
    const btnClose = document.getElementById('sb-close');
    let idx = 0;

    function show(i) {
      idx = (i + imgs.length) % imgs.length;
      const img = imgs[idx];
      sbImg.src = img.src;
      sbImg.alt = img.alt;
      sbCaption.textContent = img.alt || '';
      sb.classList.add('open');
    }

    function close() {
      sb.classList.remove('open');
      sbImg.src = '';
      sbCaption.textContent = '';
    }

    imgs.forEach((img, i) => img.addEventListener('click', () => show(i)));
    btnPrev.addEventListener('click', (e) => { e.stopPropagation(); show(idx - 1); });
    btnNext.addEventListener('click', (e) => { e.stopPropagation(); show(idx + 1); });
    btnClose.addEventListener('click', close);
    sb.addEventListener('click', (e) => { if (e.target === sb) close(); });

    document.addEventListener('keydown', (e) => {
      if (!sb.classList.contains('open')) return;
      if (e.key === 'Escape') close();
      if (e.key === 'ArrowLeft') show(idx - 1);
      if (e.key === 'ArrowRight') show(idx + 1);
    });
  })();
</script>
