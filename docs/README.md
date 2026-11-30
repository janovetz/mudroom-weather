# Mudroom Weather — Documentation

Mudroom Weather is a single-page weather display for an always-on tablet. It also works on phones and desktop browsers. Everything is in `index.html`: no build step, no server-side code, no API keys.

- [Setup](#setup)
- [Screen layout](#screen-layout)
- [What to wear](#what-to-wear)
- [Walk times](#walk-times)
- [Heads-up line](#heads-up-line)
- [Spoken summary](#spoken-summary)
- [Pet Mode](#pet-mode)
- [Dogwear](#dogwear)
- [Settings](#settings)
- [Refresh and offline behavior](#refresh-and-offline-behavior)
- [Data sources](#data-sources)
- [Development](#development)

---

## Setup

### Location

No location is built into the code. On load, the page picks a location in this order:

1. The `lat`, `lon` and optional `name` query parameters:
   ```
   https://janovetz.github.io/mudroom-weather/?lat=45.00&lon=-122.00&name=Home
   ```
2. The last location saved in the browser.
3. The device location (needs permission and HTTPS or `localhost`).
4. If none of those work, Settings opens so you can search for a town or ZIP code.

For US locations without a `name`, the nearest town is looked up from the National Weather Service.

### Tablet (kiosk) use

- Open the page from a bookmark or home-screen icon. It runs full screen when added to the home screen.
- **Android:** open your bookmarked `?lat=…&lon=…` link once in Chrome (this saves the location), then choose ⋮ → **Install app** (or **Add to home screen** → **Install**). The installed app opens full screen with no address, status or navigation bars (`display: fullscreen` in `manifest.webmanifest`); swipe in from an edge to show the system bars briefly. It starts at the site root and uses the saved location. For a dedicated wall tablet, a kiosk browser such as Fully Kiosk Browser can also restart the page after a reboot or power loss.
- The screen is kept awake with the Screen Wake Lock API (HTTPS only).
- The page reloads itself every 12 hours.
- The layout is tuned for 1440×960 landscape. Portrait screens and phones get a stacked, scrolling layout.
- Supported browsers: current Safari, Chrome, Edge and Firefox. Older devices (for example iOS 12) are not supported.

---

## Screen layout

| Area | Contents | Interaction |
|---|---|---|
| Header | Place name, update status, clock and date | 🔊 reads the [spoken summary](#spoken-summary); ⚙ opens Settings |
| Alerts | Active NWS watches, warnings and advisories (US only). Warnings and Severe/Extreme alerts are red; others are orange. | Tap to expand the full text |
| Conditions | Icon, temperature, sky, feels-like, today's high and low, and the [walk dial](#walk-times) | Tap the dial for the hour-by-hour walk breakdown |
| What to wear | Six tiles (seven with [Dogwear](#dogwear) on) plus a one-line reason. See [What to wear](#what-to-wear). | Tap a tile for its reasoning. **Out for N hr** sets the time out. |
| Heads-up | Notable changes in the next 18 hours. See [Heads-up line](#heads-up-line). | — |
| Stats | Wind (with gusts when they exceed the sustained speed by 8+), humidity and dew point, UV and US AQI, pressure, next sunrise or sunset | Hover AQI for the PM2.5 value |
| NWS forecast | The next two NWS text forecast periods (US only) | — |
| Radar | Animated radar loop with the home location marked; each frame shows its age (e.g. "15 min ago") | Tap the map to toggle full screen (Esc exits). + / − zoom around home; ⌂ re-centers. ▶/❚❚ plays or pauses. On touch screens in the stacked layout (portrait or under 760px wide), one-finger swipes over the inline map scroll the page, so panning needs full screen; pinch still zooms. |
| Forecast strip | Next 24 hours → 7 days → all available days (up to 16) | Tap to cycle views |

In the forecast strip, the shaded bar behind each column shows the chance of precipitation (from 10%); the percentage is printed from 20%.

AQI uses the EPA categories: Good (0–50), Moderate (51–100), Sensitive (101–150), Unhealthy (151–200), Very unhealthy (201–300), Hazardous (301+).

### Radar fading

The US composite can include large areas of weak, scattered returns, often with sharp blocky edges from the clutter check Iowa Environmental Mesonet applies when building it. At full strength these look as significant as real precipitation, so the app fades weak returns in the browser. Each tile's colors are converted back to dBZ to set the pixel's opacity:

| Return | Pixel opacity | Constant |
|---|---|---|
| 25 dBZ and up | Full | `RADAR_FULL_DBZ` |
| 0 to 25 dBZ | Rises along a curve from 10% to full (about 29% at 10 dBZ, 69% at 20 dBZ) | `RADAR_FADE_CURVE` |
| 0 dBZ and below | 10% | `RADAR_FADE_DBZ`, `RADAR_MIN_ALPHA` |

This is on top of the 75% opacity of the whole radar layer. Fading is always on and applies only to the US composite; RainViewer frames are shown as delivered.

---

## What to wear

Recommendations cover the **time out**: from now until 1, 2 or 3 hours from now, chosen with **Out for N hr**. They update every minute. Tap any tile for the values and set points behind its pick.

### Terms

| Term | Meaning |
|---|---|
| Expected precipitation | Hours in the time out whose precipitation chance is at least the *Count as expected* set point (default 40%) |
| Peak rate | The highest of the current precipitation rate and the expected hourly amounts |
| Showers possible | Any hour in the time out with precipitation in the forecast and a chance at or above the *Soft Shell* chance set point |
| Coldest feels-like | The lowest apparent temperature from the hour before now through the end of the time out |
| Wet-feet chance | `1 − (1 − ground) × (1 − sky)`. *Ground* is the last 12 hours of precipitation relative to 0.10 in, with older rain counting less (it halves every *dries by half* hours). *Sky* is the highest hourly precipitation chance during the time out. |
| Snow on the ground | Forecast snow depth of at least 0.05 ft (about 0.6 in / 1.5 cm) at the start of the time out |
| Ground surface | The forecast model's surface (0 cm soil) temperature. This is a model estimate for natural ground, not pavement. |

### Rules

Rules are evaluated top to bottom; the first match wins.

| Tile | Choice | When |
|---|---|---|
| **Headwear** | Gore-Tex | Peak rate ≥ *Gore-Tex hat* set point, or anything heavier than light drizzle is forecast |
| | Insulated | Insulation is Heavy |
| | Cap | Insulation is Medium, UV ≥ *Cap* set point, the shell is Gore-Tex (light drizzle), or showers are possible |
| | None | Otherwise |
| **Shell** | Gore-Tex | Peak rate ≥ *Gore-Tex shell* set point, or precipitation is reported now |
| | Soft Shell | Showers are possible, or wind ≥ *Soft Shell wind* set point |
| | None | Otherwise |
| **Insulation** | Heavy / Medium / Light / None | Coldest feels-like is below the Heavy, Medium or Light set point; None when it's at or above Light. Heavy includes gloves. |
| **Shell (Pants)** | Gore-Tex | Peak rate ≥ *Shell pants* set point, or moderate or heavier rain, snow or storms are forecast |
| | None | Otherwise |
| **Footwear** | Yak Trax | Freezing rain or drizzle is forecast, or ground surface ≤ *Yak Trax* set point **and** there is snow on the ground, snow expected, or the ground is still at least 25% wet |
| | Gore-Tex | The shell is Gore-Tex, there is snow on the ground, or wet-feet chance ≥ *Gore-Tex footwear* set point |
| | Light | Otherwise |
| **Hi-Viz** | On | The start or end of the time out falls in low light: from *Hi-Viz* minutes before sunset until the same number of minutes after sunrise |
| **Dogwear** | On | [Dogwear](#dogwear) is turned on, and the air is below the temperature set point or expected precipitation reaches the precipitation set point |

### Set points

Adjust these in Settings → *What to wear*. They are stored in °F, inches and mph and shown in your chosen units. **Reset to defaults** restores the values below.

| Group | Set point | Default | Range |
|---|---|---|---|
| Headwear | Gore-Tex when drizzle ≥ | 0.02 in/hr | 0.01–0.20 |
| | Cap when UV index ≥ | 5 | 1–11 |
| Shell | Gore-Tex when rain/snow ≥ | 0.01 in/hr | 0.01–0.10 |
| | Soft Shell when shower chance ≥ | 25% | 5–80% |
| | Soft Shell when wind ≥ | 15 mph | 5–40 |
| Insulation | Heavy / Medium / Light below | 32 / 48 / 60 °F | −10–80 °F |
| Shell pants | Shell pants when rain/snow ≥ | 0.10 in/hr | 0.02–0.50 |
| Footwear | Gore-Tex when wet-feet chance ≥ | 50% | 10–90% |
| | Ground dries by half every | 4 hr | 1–12 |
| | Yak Trax when ground surface ≤ | 32 °F | 26–38 °F |
| Visibility | Hi-Viz from before sunset / after sunrise | 15 min | 0–60 |
| Pet Mode | Warn when air temperature ≥ | 77 °F | 65–95 °F |
| | …or ground surface ≥ | 115 °F | 90–140 °F |
| Dogwear | When air temperature below | 32 °F | −10–60 °F |
| | …or precipitation reaches | Light rain/snow | Drizzle, Light, Moderate or Heavy rain/snow |
| Walk times | Comfortable from feels-like | 45 °F | 0–65 °F |
| | …up to | 75 °F | 55–95 °F |
| Forecast | Count rain/snow as expected at chance ≥ | 40% | 10–90% |

---

## Walk times

The watch face next to the current conditions shows how good each of the next 12 hours is for a walk. The hour and minute hands show the current time. The colored rim starts at the hour hand and runs clockwise for 12 hours, from red (poor) through yellow to green (great); a thin black gap at the hour hand marks where the 12 hours end. A white arc outside the rim marks the best time to go, and the center names its start time (**Now** or, for example, **3p**). The best window is as long as the time out chosen with **Out for N hr**.

Tap the dial for the details: a larger dial with real hour labels (and a dashed red arc over the hours to avoid), the best and avoid windows with what drives them, and an hour-by-hour list of rating, feels-like, precipitation chance, wind and the reasons for each hour's score. Tap outside the box, **Done** or Esc to close it. The dial and the details update every minute.

### Scoring

Each hour starts at 100. Every problem takes its share off what's left (score × (1 − share)), so two moderate problems rank below either one alone.

| Problem | Share taken off | Notes |
|---|---|---|
| Precipitation | Chance × severity | Severity by [precipitation level](#dogwear): drizzle 45%, light 65%, moderate 85%, heavy 100%; a chance with a dry forecast counts 35%. Thunderstorms and freezing rain count the whole chance. |
| Cold | (comfortable-from − feels-like) ÷ 40 °F, up to 80% | Feels-like averaged over the hour |
| Heat | (feels-like − comfortable-up-to) ÷ 20 °F, up to 80% | |
| Hot paws | 40% | [Pet Mode](#pet-mode) on and the air or ground surface reaches its Hot Paws set point |
| Wind | (wind − 10 mph) ÷ 30 mph × 70%, up to 70% | The higher of sustained wind and 70% of the gust |
| Darkness | 25% (half for an hour that includes sunrise or sunset) | |

Ratings: **Great** 80+, **Good** 60–79, **Fair** 40–59, **Poor** under 40.

- **Best**: the time out (1–3 hours) with the highest average score, starting now or on the hour, between 6 AM and 10 PM. A start within 3 points of the top score wins if it's sooner.
- **Avoid**: the run of Poor hours (between 6 AM and 10 PM) around the worst one, shown only when it scores at least 20 points below the best.

The comfortable range is set in Settings → *What to wear* → *Walk times*. The other weights are constants in `walkHours()`.

---

## Heads-up line

A short summary of the next 18 hours. Each item appears only when it applies:

| Item | Condition |
|---|---|
| Hot Paws Warning | [Pet Mode](#pet-mode) is on and it's hot during the time out |
| *Rain/snow* likely around *time* | Dry now; an hour with ≥ 50% chance and precipitation in the forecast is coming |
| Precipitation should end around *time* | Wet now; a dry hour is coming |
| Wet through at least *time* | Wet now and for the whole 18 hours |
| *N* in of snow possible | Total snowfall ≥ 0.2 in (0.5 cm) |
| Below freezing by *time* | Above freezing now, at or below freezing later |
| Warming to *N*° | Rises ≥ 12 °F above the current temperature |
| Dropping to *N*° by *time* | Falls ≥ 15 °F below the current temperature |
| Gusts to *N* mph | Gusts ≥ 35 mph (55 km/h) within 12 hours |
| No umbrella needed today | None of the above precipitation items, and today's highest chance is under 25% |

---

## Spoken summary

The 🔊 button in the header reads a short summary using the browser's built-in speech (no network service). Tap again to stop. The button is hidden if the browser has no speech support.

If the forecast is [out of date](#refresh-and-offline-behavior), the summary starts with a warning giving the time of the last update. Then it contains, in order:

1. Temperature (with units), sky, feels-like when it differs by 3° or more, today's high and low
2. Names of active NWS alerts
3. The heads-up items, except the umbrella note
4. The best time for a walk, and the hours to avoid if any (see [Walk times](#walk-times))
5. What to wear for the time out. Tiles set to None and Light footwear are skipped.

Example:

> 72 Fahrenheit and clear. High 75, low 50. Dropping to 57 by 6 AM. Best time for a walk: now. For 2 hours: cap and light insulation.

---

## Pet Mode

On by default; toggle it in Settings → *Display* → **Pet Mode**. When it's on, a red **Hot Paws Warning - Check pavement temperature!** leads the heads-up line and the spoken summary whenever, during the time out:

- the air temperature reaches the *air* set point (default 77 °F), **or**
- the model's ground-surface temperature reaches the *ground* set point (default 115 °F).

Pavement in direct sun can be much hotter than either value; the warning is a prompt to check, not a measurement.

---

## Dogwear

Off by default; toggle it in Settings → *Display* → **Dogwear**. When it's on, a dog icon tile shares the Hi-Viz cell in the what-to-wear panel. The dog is bright when gear is suggested and crossed out when it isn't; tap it for the reason. Suggested dogwear is also read in the spoken summary.

Dogwear is suggested when, during the time out:

- the air temperature (not feels-like) drops below the temperature set point (default 32 °F), **or**
- the current conditions or an [expected](#terms) hour reach the precipitation set point (default light rain/snow).

Precipitation levels come from the forecast's weather code:

| Level | Weather |
|---|---|
| Drizzle | Any drizzle, including freezing drizzle |
| Light rain/snow | Light rain, light freezing rain, light snow, snow grains, light rain or snow showers |
| Moderate rain/snow | Rain, snow, moderate showers |
| Heavy rain/snow | Heavy rain, snow or showers, heavy freezing rain, thunderstorms |

---

## Settings

Open with ⚙. Changes apply immediately and are saved in the browser (`localStorage`, keys prefixed `wx.`), so each device keeps its own settings.

| Setting | Options |
|---|---|
| Location | Search by city or ZIP, or **Use my location** |
| Units | °F · mph · in, or °C · km/h · mm |
| Display | **Dim at night**: dims the screen from 1 hour after sunset until 30 minutes before sunrise. Any touch brightens it for 60 seconds. **Pet Mode**: see [Pet Mode](#pet-mode). **Dogwear**: see [Dogwear](#dogwear). |
| What to wear | Set points; see [Set points](#set-points) |

The bottom of the dialog shows the page size in CSS and device pixels, which helps when sizing for a specific tablet, and links to this documentation (it opens in a new tab).

### About

The About box shows the first time the page opens on a device and stays until it is dismissed (**Got it**, Esc, or a tap outside it). Open it again with **Settings → About**. It links to this documentation and the source, and shows the version: the date and time the page was built, taken from the `Last-Modified` time GitHub Pages sends for the deployed page.

---

## Refresh and offline behavior

| Data | Refresh |
|---|---|
| Forecast and current conditions | Every 10 minutes (every 60 seconds while failing) |
| NWS alerts | Every 5 minutes |
| NWS text forecast, air quality | Every 10 minutes |
| Radar | Every 5 minutes; only the newest frame is fetched |
| What to wear, heads-up, walk dial, Hi-Viz, dimming | Every minute |
| Whole page | Reload every 12 hours |

On load, the page draws immediately from the last saved forecast, then refreshes in the background. Every request times out after 20 seconds, so a stalled request is retried instead of hanging.

The header shows how fresh the Open-Meteo forecast is. Radar, alerts, the NWS text and air quality come from other servers, so they can be current while the forecast is not.

| Header | Meaning |
|---|---|
| **Updated N min ago** | Last forecast fetch succeeded |
| **Updated N min ago · retrying** | The latest fetch failed; the data on screen is still under 20 minutes old |
| **Forecast out of date · *reason*** (orange) | No successful fetch for over 20 minutes |
| **Forecast unavailable · *reason*** | No forecast has loaded yet for this location; the loading screen gives the full reason |

When the forecast is out of date, an orange banner under the header gives the time of the last update and the full reason, and everything drawn from the forecast (current conditions, what to wear, the walk dial, heads-up, stats and the forecast strip) is greyed out. Tap the banner to retry immediately. Reasons:

| Reason | Cause |
|---|---|
| `HTTP 429`, `HTTP 5xx`, … | Open-Meteo answered with an error. The banner includes Open-Meteo's own explanation when it sends one (e.g. a request limit). |
| `timed out` | No answer within 20 seconds |
| `no network` | The device reports no network connection |
| `can't connect` | The request never reached Open-Meteo or its reply was unreadable: server down, DNS or ad-blocker filtering `api.open-meteo.com`, or an error sent without CORS headers (which browsers hide from the page) |
| `bad response` | The reply wasn't valid JSON |

Returning to the page after it's been hidden (e.g. reopening the home-screen app, whose timers the OS pauses in the background) immediately redraws everything for the current time from the data on hand, then refreshes anything that's out of date.

---

## Data sources

All sources are free and need no API key.

| Data | Source |
|---|---|
| Forecast, current conditions, ground surface temperature | [Open-Meteo Forecast API](https://open-meteo.com/) |
| Air quality (US AQI, PM2.5) | [Open-Meteo Air Quality API](https://open-meteo.com/en/docs/air-quality-api) |
| Alerts, text forecast, town names (US) | [National Weather Service API](https://www.weather.gov/documentation/services-web-api) |
| Radar, contiguous US | [Iowa Environmental Mesonet](https://mesonet.agron.iastate.edu/) NEXRAD composite: 11 frames, 5 minutes apart, [weak returns faded](#radar-fading) |
| Radar, elsewhere | [RainViewer](https://www.rainviewer.com/api.html) |
| Location search | [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api) |
| Basemap | [Esri](https://www.esri.com/) Dark Gray Canvas |
| Map library | [Leaflet](https://leafletjs.com/) 1.9.4 |

---

## Development

Serve the folder with any static server and open it in a browser:

```
python3 -m http.server 8765
```

Then open <http://localhost:8765/>. Device location and the screen wake lock need `localhost` or HTTPS.

The site is published by GitHub Pages from the `main` branch; every push to `main` goes live.

| Part of `index.html` | Purpose |
|---|---|
| `WEAR_DEFAULTS`, `WEAR_SLIDERS` | What-to-wear set points, defaults and slider ranges |
| `whatToWear()` | What-to-wear rules and tile reasons |
| `headsUp()`, `hotPaws()` | Heads-up line and Pet Mode check |
| `walkHours()`, `walkDial()` | Walk-time scores, best and avoid windows, and the dial |
| `spokenSummary()` | Text for the spoken summary |
| `radar` | Map, radar frames and animation |
| `cacheKey()` | Version of the saved forecast; bump it when the requested API fields change |

`manifest.webmanifest` makes the page installable on Android; its icons (`icon-192.png`, `icon-512.png`) are rendered from `assets/icon-app.svg`, a full-bleed version of `favicon.svg` with the artwork inside the area Android launchers may crop to a circle.
