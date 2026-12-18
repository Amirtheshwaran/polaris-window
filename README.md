# Polaris Window

<a href="https://amirtheshwaran.github.io/polaris-window/media/polaris-window-demo.mp4"><img src="media/demo-film-poster.jpg" alt="Watch the 30-second Polaris Window demo film" width="100%"></a>

### ▶ [Watch the 30-second demo film](https://amirtheshwaran.github.io/polaris-window/media/polaris-window-demo.mp4)

**Explore lunar south pole illumination, Earth visibility, and candidate landing windows.**

NASA Space Apps Challenge 2026 (*Lunar Landing Site Navigator*). Named a **Global Nominee** after placing second at the Mountain View local event (independent community hackathon project; not endorsed by NASA, and not a Global Winner).

**Live app: [amirtheshwaran.github.io/polaris-window](https://amirtheshwaran.github.io/polaris-window/)** · [Classroom missions](https://amirtheshwaran.github.io/polaris-window/learn.html) · [30-second demo mode](https://amirtheshwaran.github.io/polaris-window/#demo=1)

| | |
|---|---|
| ![3D south pole with the Artemis III candidate regions](media/1-overview-regions.png) | ![Site details: horizon silhouette with Sun and Earth paths](media/2-stand-at-site.png) |
| **3D south pole** from NASA LOLA terrain on the LROC globe, with the nine Artemis III candidate regions (official USGS footprints) | **Site details & horizons:** the real terrain skyline, with the Sun path (white) and Earth path (gray) |
| ![Window finder ranking landing dates](media/3-best-landing-date.png) | ![Best landing spots heatmap](media/4-best-landing-spots-heatmap.png) |
| **Find a landing date:** ranks every landing slot from 2025 to 2030 and explains the top window | **Best landing spots:** Sun + Earth + flat ground for any date range |
| ![Lander battery and power check](media/7-lander-survival.png) | ![Side-by-side site comparison](media/8-compare-sites.png) |
| **Lander battery & power check:** battery simulated hour by hour from real sunlight | **Side-by-side comparison:** sunlight, Earth view, darkness and power for up to 4 sites |

![Our sunlight map vs NASA's published map](media/5-validation-vs-nasa.png)
*Validation (core 80 x 80 km grid, 312.5 m cells): modeled sunlight (center) vs. NASA PGDA `AVGVISIB_75S_120M_201608` (left), r = 0.990, MAE 1.5 pts (regional 384 x 384 km grid, 1.5 km cells: r = 0.971, MAE 2.1 pts).*

![Our Earth-visibility map vs NASA's published map](media/6-earth-validation-vs-nasa.png)
*Validation (core 80 x 80 km grid, 312.5 m cells, any-part-of-disc criterion): modeled Earth visibility vs. NASA PGDA `AVGVISIB_75S_120M_201608_EARTH`, r = 0.992, MAE 1.8 pts (regional 384 x 384 km grid: r = 0.985, MAE 2.9 pts).*

Polaris Window is a browser-based mission planner for the lunar south pole. It uses real NASA terrain and ephemeris to answer the planner's question directly: *which site, and which landing date, gives us the power and the direct-to-Earth comms we need?*

## Features

| | |
|---|---|
| **Live 3D south pole** | 384 × 384 km of NASA LOLA terrain (80 m DEM). Scrub or play the timeline to inspect horizon shadows. Grid shadows come from the precomputed 120-azimuth horizon grids (`hz_core`, `hz_regional`), while named-site stats use 720-azimuth profiles on the full 80 m DEM. |
| **Stand at site** | 360° horizon panorama for any site, showing the Sun path and Earth path for the next lunation, with the current Sun and Earth drawn against the real skyline. One click drops you to the surface in 3D. |
| **Auto window finder** | Enter a mission length and minimum sunlight, Earth visibility, darkness and blackout limits. It scores every 6-hour landing slot from 2025 to 2030 at every site and ranks up to 5 non-overlapping windows per site. |
| **Side-by-side compare** | Compare 2 to 4 sites, or compare up to 4 landing dates at one site: sunlight %, Earth visibility %, sun AND Earth %, longest darkness, longest comms blackout and solar energy, plus charts for each lunation. |
| **Heatmap mode** | Colors the whole region by sunlight, Earth visibility, or both, for any date range. It's computed live in the browser from 131k precomputed terrain horizons. |
| **12-month landing calendar** | A calendar for any site: one square per day, shaded from bright (Sun and Earth all day) through partial and Sun-only to dark (night). Click a day to go there. |
| **Lander battery & power check** | Pick a solar panel, battery and power use, and the battery is simulated hour by hour with the real sunlight at that site and date. It's a game for students and a sizing check for planners. |
| **Sight-lines and cold-trap map** | Lines from the selected site to the Sun and Earth (solid = clear, dashed = blocked by terrain), plus a one-click map of places that received no sunlight from 2025 to 2030 (candidate cold traps; this does not by itself establish ice). |
| **Real CLPS case study** | IM-2 *Athena* (March 2025): our model shows its site and date were excellent, and that it was lost to a crater too small for 80 m maps, which explains why finer hazard maps come next. |
| **Drop your own site** | Click anywhere on the terrain. Custom sites get full statistics, a panorama and window ranking. |
| **Checked against NASA maps** | Core 80 × 80 km grid (312.5 m cells): sunlight r = 0.990 (MAE 1.5 pts, 98.9% within 10 pts) and Earth visibility r = 0.992 (MAE 1.8 pts, 97.3% within 10 pts). Regional 384 × 384 km grid (1.5 km cells): sunlight r = 0.971 (MAE 2.1 pts, 97.1% within 10 pts) and Earth visibility r = 0.985 (MAE 2.9 pts, 94.3% within 10 pts). JPL Horizons Sun/Earth elevation check at Connecting Ridge across 5 epochs in 2027–2028: max absolute diff 0.0007° (Earth 0.0000°, Sun +0.0007°). |
| **Mission brief** | One click produces a printable or PDF report for the chosen site and landing date: key numbers, safety margin, panorama, 60-day outlook and a day-by-day table. |
| **Shareable links + QR** | Every view (site, date, tab, heatmap, custom site) is encoded in the URL. The share dialog also shows a QR code, so a teacher can put it on a projector and students open the exact moment on their phones. |
| **Welcome, guided tour + Detailed mode** | A first-visit welcome card and a narrated 1-minute tour for classrooms and the public; Detailed mode (Settings) adds full controls for planners. |

## Why this is easier than existing tools

The challenge notes that tools for Sun and Earth positions exist, but their interfaces make quick decisions hard. Here is what changes:

| Planner question | With existing tools | With Polaris Window |
|---|---|---|
| Is the Sun up at my site right now? | Query JPL Horizons for Sun azimuth and elevation, then compare against a terrain horizon you build yourself from LOLA data | Pick the site: the panorama shows the Sun against the real horizon |
| When can we talk to Earth? | Repeat the Horizons query for Earth, hour by hour, and check terrain blocking by hand | The Earth path and a 60-day strip show every blackout |
| Which landing date is best for a 14-day mission? | Script thousands of ephemeris queries plus horizon checks | Enter the mission rules to scan 6-hour landing slots across 2025–2030 in the browser |
| Which of the Artemis III regions is best? | Repeat all of the above for each region | Compare up to 4 sites side by side, or ask the window finder for all 9 regions at once |
| Can my lander survive the night? | Build your own power model | Move three sliders |
| How is accuracy verified? | Independent custom modeling required | Compared against NASA PGDA 2009–2013 maps (core r = 0.990 / 0.992; regional r = 0.971 / 0.985) and JPL Horizons at Connecting Ridge (5 epochs, max diff 0.0007°) |

## How it works

```mermaid
flowchart TD
  A["NASA LRO LOLA<br/>80 m polar terrain"] --> B["Horizon<br/>ray-tracing<br/>131k points<br/>120 directions<br/>220 km range"]
  C["NASA/JPL<br/>NAIF SPICE<br/>DE440"] --> D["Hourly Sun<br/>and Earth<br/>2025–2030"]
  E["USGS<br/>Artemis III<br/>regions"] --> F["Best flat spot<br/>per region"]
  B --> G[("Static data<br/>~10 MB")]
  D --> G
  F --> G
  G --> H["Browser app<br/>no server<br/>Three.js"]
  H --> I["3D terrain<br/>landing dates<br/>compare<br/>heatmaps<br/>power check"]
  J["NASA PGDA maps<br/>JPL Horizons"] -. "validation<br/>r = 0.99" .-> H
```

* **Horizons:** for each grid point (two 256 × 256 grids: 1.5 km over ±192 km, 312 m over the central ±40 km), we march rays in 120 directions across the DEM and keep the maximum elevation angle, including lunar curvature (`d²/2R`). Named sites use 720 directions on the full 80 m DEM.
* **Ephemeris:** SPICE `spkpos` gives Sun and Earth in `MOON_ME`, the same body-fixed frame as LOLA, hourly from 2025 to 2030 (52,584 steps).
* **In the browser:** for any site and time, convert the Sun and Earth vectors to local azimuth and elevation, then compare them with the terrain horizon at that azimuth. Sunlight uses the solar disc fraction. Earth visibility uses a line of sight to Earth's center, with topocentric parallax.
* There is no backend server to deploy or maintain; everything runs statically in the browser (~10 MB compressed download using `.dgz` horizon grids).

## Run locally

```bash
cd web && python3 -m http.server 8000   # open http://localhost:8000
```

Test the site with gzip headers matching GitHub Pages:

```bash
python tools/serve_like_pages.py web 8000
```

### Tests and reproducible verification (no raw DEMs required)

Browser science checks (zero external dependencies):

```bash
node tests/test_js_science.mjs
```

Python pipeline unit tests (requires `pytest`, `numba`, `spiceypy`, `numpy`, `scipy`):

```bash
python -m pytest tests -q
```

Verify the committed static outputs directly with `numpy` and the Python standard library:

```bash
python -c "
import gzip, json, numpy as np
ep = np.fromfile('web/data/ephem.bin', dtype=np.float32).reshape(-1, 6)
assert ep.shape == (52584, 6), ep.shape
raw = np.fromfile('web/data/hz_core.bin', dtype=np.uint8).reshape(65536, 120)
d = np.frombuffer(gzip.decompress(open('web/data/hz_core.dgz', 'rb').read()), dtype=np.uint8).reshape(65536, 120)
assert np.array_equal((np.cumsum(d.astype(np.int16), axis=1) % 256).astype(np.uint8), raw)
sites = {s['id']: s for s in json.load(open('web/data/sites.json'))}
print('ephem.bin:', ep.shape, '| hz_core round-trip: OK | sites:', len(sites))
print('clps_im2 validation:', sites['clps_im2']['validation'])
"
```

### Rebuild the static dataset

Warning: running only `build.py` and `validate.py` overwrites `sites.json` and drops the 9 USGS Artemis III regions, `clps_im2`, slope layers, Earth validation, and `.dgz` packs. Run the full 7-step pipeline in order:

```bash
pip install numpy scipy numba spiceypy matplotlib pyshp pytest
python pipeline/build.py <raw_dir>
python pipeline/regions.py <raw_dir> <usgs_grids_dir>
python pipeline/casestudy.py <raw_dir>
python pipeline/slope.py <raw_dir>
python pipeline/validate.py <raw_dir>
python pipeline/validate_earth.py <raw_dir>
python pipeline/pack.py
```

`<raw_dir>` must contain `ldem_80s_80m.img`, the five SPICE kernels listed below, `avgvisib_75s_120m_201608.img`, and `avgvisib_75s_120m_201608_earth.img`. `<usgs_grids_dir>` holds the USGS Artemis III shapefiles (`*_1km_S_Grid.shp`).

## Data sources

* NASA LRO LOLA gridded polar DEM `LDEM_80S_80M` from the PDS Geosciences Node
* NASA SVS CGI Moon Kit / LROC WAC global lunar mosaic (`web/data/moon_globe.jpg`, 2048 × 1024)
* NASA/JPL NAIF SPICE kernels: `de440s.bsp`, `moon_pa_de440_200625.bpc`, `moon_de440_250416.tf`, `pck00011.tpc`, `naif0012.tls`
* NASA GSFC PGDA Lunar Polar Illumination `AVGVISIB_75S_120M_201608` and Earth-visibility `AVGVISIB_75S_120M_201608_EARTH` (Mazarico et al., 2011, *Icarus* 211), used for validation
* USGS Artemis III candidate landing region footprints (McClernan 2024, [doi:10.5066/P1MEQ6UK](https://doi.org/10.5066/P1MEQ6UK))
* JPL Horizons API, used for ephemeris validation at Connecting Ridge (5 epochs, 2027–2028)

## Calibration, assumptions, and limits

* **Validation scope and single-pixel spread:** The headline r = 0.990 (Sun) and r = 0.992 (Earth) values apply to the central 80 × 80 km core grid (312.5 m cells); the 384 × 384 km regional grid (1.5 km cells) scores r = 0.971 (Sun) and r = 0.985 (Earth). Individual sites on steep rims show larger single-pixel differences vs. NASA's 120 m map (for example `a3_haworth` and `a3_de_gerlache_rim_2`) due to 80 m vs. 120 m DEM resolution and local slope gradients.
* **Earth-visibility criterion mismatch:** Offline validation (`pipeline/validate_earth.py`) checks whether any part of Earth's disc clears the horizon (`el + EARTH_R > h`), while the live browser app (`web/js/data.js`) checks Earth's center (`el > h + mask`, with an optional 1–5° antenna mask in Detailed mode).
* **JPL Horizons check:** The 0.0007° max difference (`0.0000°` Earth, `+0.0007°` Sun) was measured at a single site (Connecting Ridge) across five epochs in 2027–2028.
* **Observer and site geometry:** Observer height is 2 m. Each Artemis III region pin is our highest-scoring spot inside the footprint (Sun + Earth on slope ≤ 8°), not a NASA-designated landing point. Mons Mouton Plateau uses an approximate 15 km box anchored on a third-party reference center (`pipeline/regions.py`). `a3_peak_near_cabeus_b` sits at radius 194.89 km: its horizon and statistics come from the 80 m DEM, while its visual marker rests on the smooth sphere just outside the 190 km terrain mesh cutoff.
* **Custom sites and power model:** Custom-site horizons are interpolated from the precomputed 120-azimuth grids. Power assumes a 10 m², 30%-efficient, vertical sun-tracking array (note: interactive defaults in the battery panel are 4 m², 40 kWh, 500 W). The tool does not model relay satellites (direct-to-Earth only) or hazards smaller than the 80 m terrain grid (rocks, small craters).
* **Documentation & licensing notes:** The design/planning snapshots under `docs/` (and parts of `AUDIT.md`) predate the final r187 / 52,584-step build and are kept as historical project records. No root `LICENSE` file is currently assigned (bundled libraries retain their MIT licenses under `web/vendor/`).

**Scientific Scope & Non-Endorsement:** Polaris Window is an educational and mission-feasibility exploration tool developed for the NASA Space Apps Challenge 2026. It is not an operational flight computer, does not evaluate sub-80 m micro-hazards (such as boulders, steep micro-slopes, or surface regolith stability), and does not imply NASA endorsement, mission flight readiness, or guaranteed landing safety.

