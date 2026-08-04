# Changelog

Manual log of changes to the Aircraft Tracker app. Newest entries at the top.

Format for each entry:
- **What I added** — the feature/change
- **Bug?** — what broke, if anything
- **Fix** — what solved it

---

## Auto-refresh
**What I added:** Aircraft data now auto-refreshes every 30 seconds (`setInterval(loadSampleData, refreshInterval)`), plus a `#refresh-message` status line and a disabled/"Loading..." state on the Refresh button while a fetch is in flight.

**Bug 1:** A stray extra `}` sat between the `catch` block and `finally` in `loadSampleData()` → syntax error → the entire script failed to load (blank map, no markers, nothing worked).
**Fix:** Removed the extra brace so `try { } catch { } finally { }` is structured correctly.

**Bug 2:** `<p id="refresh-message">` was placed *inside* the `<button>` element in `index.html`. Buttons can only contain inline content, not block elements like `<p>` — browsers silently restructure invalid markup like this, which breaks the button.
**Fix:** Moved `#refresh-message` outside the `<button>`, as a sibling element.

**Bug 3:** `refreshMessage.textContent` was only ever set on failure, never cleared on success — so once one refresh failed, the error message would stay on screen forever, even after later refreshes succeeded.
**Fix:** Clear `refreshMessage.textContent` at the end of a successful fetch.

---

## Call sign search
**What I added:** A search bar (`#aircraft-search` + Search button) that finds one specific aircraft by exact call sign, pans/zooms the map to it, opens its popup, and shows a status message (found/not found/empty input).
**Bug?** None active with the current sample data, but a risk to watch: `matchingAircraft.callsign.trim()` assumes every aircraft has a callsign. Real flight-tracking data sometimes omits it, which would crash the search with a "Cannot read properties of undefined" error. Same category as the earlier `formatValue()` guard — worth wrapping in a safe check before hooking up a live API.
**Fix:** —

---

## Callsign filter
**What I added:** A filter bar (`#callsign-filter` input + Apply/Clear buttons) that narrows the map down to aircraft whose callsign matches what you type.

**Bug 1:** `applyCallsignFilter()` and the two filter button listeners were defined *inside* `loadSampleData()` instead of at the top level. Since `loadSampleData()` re-runs every time the Refresh button is clicked, each refresh re-registered the listeners → clicking "Apply Filter" would run the filter multiple times (once per refresh so far), stacking up.
**Fix:** Moved `applyCallsignFilter()` and both `addEventListener` calls out to the top level of `app.js` so they only register once, on initial page load.

---

## Refresh button
**What I added:** A button to re-fetch aircraft data on demand instead of only loading once on page load.
**Bug?** None logged.
**Fix:** —

---

## Cleaner details panel
**What I added:** Restyled the sidebar "Selected Aircraft" card (`.detail-card`, `.detail-row`, etc.) and added a `location` field to the JSON data + detail panel.

**Bug 1:** Restyling the detail card accidentally deleted the `.plane-marker` CSS rule entirely from `style.css` → plane icons disappeared from the map again.
**Fix:** Re-added `.plane-marker` styling to `style.css`.

**Bug 2:** `renderAircraftDetails()` referenced `aircraft.country` and `aircraft.location`, but the JSON only had `origin_country` (no `location` at the time) → those fields always showed "Unknown".
**Fix:** Pointed `country` at `aircraft.origin_country`; temporarily removed the `location` row since no matching data existed yet.

**Bug 3:** After adding `location` to the JSON, the new "Location" row got pasted *after* the closing backtick of the template literal instead of inside it → raw HTML sitting in plain JS, syntax error, entire app crashed (map and all).
**Fix:** Moved the Location `<div>` back inside the template literal and added the missing `location` variable (`formatValue(aircraft.location, "Unknown")`).

---

## Aircraft heading
**What I added:** `heading` field to the sample JSON data, and rotated the plane icon in `addAircraftToMap()` based on heading (`rotation = heading - 45`).
**Bug?** None logged.
**Fix:** —

---

## Plane icons
**What I added:** Replaced default Leaflet pin markers with a custom `L.divIcon` showing a plane emoji (`.plane-marker`).

**Bug 1:** Icons didn't appear at all. `.plane-marker` CSS was accidentally nested inside `@media (max-width: 900px) { }` instead of being a top-level rule, so it only applied on narrow/mobile screens.
**Fix:** Moved `.plane-marker` out to be a normal top-level rule; kept a smaller override inside the media query for mobile.

**Bug 2:** An entire second copy of `addAircraftToMap()` got pasted *inside* the first one (nested function, never called), leaving 3 unclosed braces → syntax error, whole script failed to load (blank map, no markers, console errors).
**Fix:** Removed the broken outer wrapper, kept the working inner version (had the heading/rotation logic), and removed a duplicate `bindPopup()` call left over from the copy-paste.

---

## Initial markers + map
**What I added:** Base Leaflet map, OpenStreetMap tile layer, fetch of `data/sample-aircraft.json`, default markers with popups, and sidebar detail view on click.
**Bug?** None logged.
**Fix:** —
