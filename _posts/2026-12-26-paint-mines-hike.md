---
layout: post
title: "Paint Mines Interpretive Park Hike"
date: 2026-12-26 08:00:00 -0700
categories: [hiking, paint-mines, 50-at-50]
description: "Winter hike through the hoodoos, caprock formations, and canyon corridors at Paint Mines Interpretive Park."
image: /images/paint-mines/paint-mines-sun-flare-prairie-trail.jpg
---

<!-- Featured inline hero image -->
![Caprock hoodoos along the trail.](/images/paint-mines/paint-mines-caprock-hoodoos-trail.jpg)

This week for my 50-at-50 goal, I headed out to Paint Mines Interpretive Park
near Calhan, Colorado. Clear blue skies and bright winter sun gave the
opportunity for some nice pictures of the clay and jasper formations.  Colors
ranged all throughout the spectrum, white, pink, purple, gray, brown, yellow.
It really was other-worldly.

It was my first time visiting the beautiful site, and from looking at the
pictures you get the impression of a nice brisk Colorado winter day, with warm
sun that makes it very comfortable.  But the temp and wind made it quite cold
and bitter. It was about 35F (just above freezing), and about 20-30 MPH
sustained winds with gusts higher.  Fair warning, I think it's like this a lot
out on the eastern plains of Colorado in the Winter, so pick your day well when
you travel out.

One interesting fact is it's a [County
Park](https://parks.elpasoco.com/parks-and-recreation/paint-mines-interpretive-park/)
(El Paso County, Colordo), and I noticed it was very well maintained and
marked.  Would be a great spot for an open trail run around the two big loops
of the park (around 5 miles total on the path).  You can read more about
[hoodoos on wikipedia](https://en.wikipedia.org/wiki/Hoodoo_(geology)), and about the
[Calhan Paint Mines Archeological District](https://en.wikipedia.org/wiki/Calhan_Paint_Mines_Archeological_District) itself.

Starting from the trailhead, there are two main loops around the exterior of
the rock formation areas. We parked in the north-west parking lot, which was
free and had spots for about 40 or 50 cars, quite large.

There are two main areas where the rock formations are visible. By far the
largest is where my GPX track goes through. There are a couple more areas on
the South-Eastern loop as well, but they are smaller. On the map you can see
the larger loops, that we cut short due to the bitter wind.  I was joined today
by my wife and two younger teens, so we adjusted on the fly a bit in order to
have fun. :)

The good news is that down in the canyon with the rock formations, you were
relatively protected from the winds so it was much more comfortable.  It's a
recommended trip for sure, but one I'd suggest checking the wind conditions on
and as always, have layers and be prepared for changing conditions.


- *Map / GPX:* [View route on Wanderer](https://trails.costack.net/trail/view/@dpb/43a0cba0376b794) · [Download GPX](/assets/gpx/2026-12-26-paint-mines.gpx)

<figure class="route-card" style="margin: 14px 0; border: 1px solid rgba(128,128,128,0.22); border-radius: 12px; overflow: hidden; background: rgba(128,128,128,0.04);">
  <div id="route-stats" style="display: flex; flex-wrap: wrap; gap: 8px 16px; align-items: center; padding: 10px 14px; font-size: 0.875rem; border-bottom: 1px solid rgba(128,128,128,0.18);">
    <span style="opacity: 0.7;">Loading GPX stats…</span>
  </div>
  <div id="route-map" style="height: 380px; width: 100%;"></div>
</figure>

<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
  const routeMap = L.map('route-map', { scrollWheelZoom: false }).setView([38.98, -104.60], 13);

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

  fetch('/assets/gpx/2026-12-26-paint-mines.gpx')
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

---

### Trail Overview

* **Route:** Paint Mines Interpretive Park Loop
* **Distance:** 4.01 km (2.49 mi)
* **Elevation Gain:** 161 m (528 ft)
* **Elevation Loss:** 162m (531 ft)
* **Duration:** 1h 00m 15s
* **Difficulty:** Easy
* **Trailhead:** Paint Mines Interpretive Park, Calhan, CO

### Route Notes & Conditions
* **Approach:** Prairie trail into the hoodoo basins and canyon corridors.
* **Traction:** Well maintained crushed rock path around the whole loop.
* **Views:** Stratified clay spires, caprock hoodoos, narrow canyons, wide prairie views
* **Weather:** 35F, 20-30 MPH bitter winds, Sunny.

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

<div class="photo-grid" id="paint-mines-grid">
  <img src="/images/paint-mines/paint-mines-sun-flare-prairie-trail.jpg"
 alt="Sun flare over prairie trail leaving from the trailhead.">
  <img src="/images/paint-mines/paint-mines-pink-cream-hoodoo-spires.jpg"
 alt="Pink and cream hoodoo spires.">
  <img src="/images/paint-mines/paint-mines-craggy-clay-spire-closeup.jpg"
 alt="Close-up of craggy clay spire.">
  <img src="/images/paint-mines/paint-mines-terracotta-canyon-alcove.jpg"
 alt="Terracotta canyon walls and alcove.">
  <img src="/images/paint-mines/paint-mines-stratified-clay-mound.jpg"
 alt="Stratified clay mound.">
  <img src="/images/paint-mines/paint-mines-caprock-hoodoos-trail.jpg"
 alt="Caprock hoodoos along the trail.">
  <img src="/images/paint-mines/paint-mines-mushroom-hoodoo-sun-glow.jpg"
 alt="Mushroom hoodoo with sun glow.">
  <img src="/images/paint-mines/paint-mines-wide-caprock-ridge.jpg"
 alt="Wide caprock ridge over pink clay.">
  <img src="/images/paint-mines/paint-mines-trail-selfie-sunglasses.jpg"
 alt="Trail selfie in sunglasses.">
  <img src="/images/paint-mines/paint-mines-canyon-corridor-hoodoo.jpg"
 alt="Canyon corridor with hoodoo.">
  <img src="/images/paint-mines/paint-mines-rim-overlook-fence.jpg"
 alt="Rim overlook. This is the main hoodoo area along the western edge of the park.">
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
    const imgs = Array.from(document.querySelectorAll('#paint-mines-grid img'));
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
