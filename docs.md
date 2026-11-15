# 3D Maps App - iPad Optimized

A real-time, device-aware maps application with compass heading, geolocation tracking, and 3D terrain visualization.

## Features

### Core Functionality
- **Geolocation Tracking**: Continuous GPS position updates
- **Compass Integration**: Device orientation sensor driving the direction arrow
- **3D Terrain Rendering**: Mapbox vector style with exaggerated elevation terrain
- **Dynamic Camera**: North-up 2D view by default, with manual map exploration

### UI Components
- **Status Bar**: Local time in 12-hour format, current temperature and weather condition, and device battery percentage
- **Direction Arrow**: Flat red navigation arrow with a black outline, anchored to the GPS position and rotated to the device heading
- **Map Compass**: A black-and-white compass rose follows map orientation; a black arrow shows device heading relative to the map when available
- **Navigation Panel**: A translucent side panel opened by the vertical Navigation tab, with a type-ahead place search through the MapLibre geocoder plugin. With a Mapbox access token (see Setup) it uses the Mapbox Search Box API, which finds businesses, addresses and places (suggestions appear as you type and the chosen one is resolved to coordinates; pressing Enter runs a full forward search); without a token, or if Mapbox fails, it falls back to Photon for place names plus Nominatim for street addresses (both on OpenStreetMap data; Nominatim is queried one second after typing stops for queries containing a digit). Choosing a result flies the map to it, drops a marker, turns follow mode off and shows a place card under the search box: a photo and short summary from Wikipedia when the place matches a nearby article (credited with a link), otherwise a Mapbox satellite image of the spot (token required) plus any details the search returned, such as category, phone, website and wheelchair access. Plain street addresses show the image and address only. The query text is sent to `api.mapbox.com` when a token is set, otherwise to `photon.komoot.io` and, for address-like queries, `nominatim.openstreetmap.org`; each chosen place's name and coordinates are also sent to `en.wikipedia.org`
- **Driving route**: Press **Navigate** on a selected place to display a blue driving route using the Mapbox Directions API. It uses a live location fix at most 30 seconds old, or requests a new one; it never uses the saved startup location as the route origin. The origin and destination coordinates are sent to Mapbox; location permission and a Mapbox token are required. The route is a snapshot, not turn-by-turn navigation or automatic rerouting. Selecting another place or clearing search removes it.
- **Vehicle Panel**: A translucent side panel opened by the vertical Vehicle tab on the left edge. A large speed readout at the top left shows the device-reported GPS speed (`coords.speed`) in mph for US, UK, Liberia and Myanmar locales, otherwise km/h; it shows 0 until the device reports a speed. The panel also renders `Panamera.stl` in a transparent 3D viewer with a soft ground shadow, which can be spun around its vertical axis by dragging
- **Control Button**: Recenter

## Technical Stack

### Libraries
- **MapLibre GL JS v4.7.1**: Open-source 3D map rendering with terrain support
- **@maplibre/maplibre-gl-geocoder 1.9.4** with **[Mapbox Search Box API](https://docs.mapbox.com/api/search/search-box/)** (optional token) or, as a fallback, **[Photon](https://photon.komoot.io/)** and **[Nominatim](https://nominatim.org/)**: Dropdown place and address search
- **[Wikipedia API](https://www.mediawiki.org/wiki/API:Main_page)** and **[Mapbox Static Images API](https://docs.mapbox.com/api/maps/static-images/)**: Photo and description in the place card
- **[Mapbox Directions API](https://docs.mapbox.com/api/navigation/directions/)**: Driving route geometry
- **Three.js r128**: Transparent, interactive Panamera STL viewer in the Vehicle panel
- **Geolocation API**: Hardware GPS access
- **DeviceOrientationEvent API**: Compass/accelerometer data

### Map Tiles & Layers
- **Base map**: [Mapbox Streets](https://docs.mapbox.com/map-styles/reference/streets/), with Mapbox vector tiles and 3D building extrusions; requires a Mapbox access token
- **Terrain elevation**: AWS Terrain Tiles (Terrarium RGB DEM, 256px, max zoom 13) with 1.5x exaggeration, hillshade, and contour lines

### Attribution
Required and shown on the map: Mapbox branding and attribution, © OpenStreetMap contributors (also the source of Photon and Nominatim search results), and AWS Terrain Tiles. Adapted weather forecasts are credited to [MET Norway](https://api.met.no/weatherapi/locationforecast/2.0/documentation), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Key Architecture

### User Position
The arrow is a MapLibre marker placed at the GPS coordinates, aligned with the map plane as the camera tilts and rotates. While follow mode is on, the camera re-centers on the user at each GPS update, so the arrow stays at the device location.

### Follow Mode
- **On** (default): camera tracks GPS position
- **Off**: turns off automatically the moment you touch the map, or when you pan, rotate, or zoom it, so you can explore freely. The arrow keeps moving to the device position
- **Back on**: tap **Recenter**

### Compass Heading
- Uses `webkitCompassHeading` on iOS (true north); elsewhere uses absolute orientation events and `360 - alpha`. Relative orientation is not treated as a north-referenced heading
- Rotates the arrow marker to the device heading
- Updates the compass heading arrow independently of the map-orientation rose
- Saves the last valid heading locally and restores the arrow on startup until a new heading is available
- Starts listening automatically, including when motion access was previously granted. On iOS 13+, **Enable compass** appears if no heading arrives; tap it to request permission because iOS requires a user gesture. Retry using the button if permission is denied or no heading arrives

### Terrain
- **Default view**: North-up and top-down; the map can still be tilted and rotated manually
- **Terrain Exaggeration**: 1.5x elevation scaling for dramatic topography

## Setup

### Prerequisites
1. iOS device (iPhone/iPad) or modern Android device with compass/GPS
2. HTTPS hosting (required for Geolocation & DeviceOrientation APIs)
3. A public Mapbox access token for the base map (see below)

### Installation
1. Deploy `index.html` to an HTTPS server
2. Open on iPad in Safari
3. Grant location permission. If **Enable compass** appears, tap it and grant motion permission when prompted

For local testing on the same computer, run `py -m http.server 8000 --bind 127.0.0.1` from the app directory and open `http://127.0.0.1:8000/`. Keep using the same address: browser permissions are associated with the site and may not persist when opening a `file://` URL. For an iPad or another device, use an HTTPS-hosted URL instead. The browser controls whether and how long it remembers location permission.

### Mapbox access token
Create a public access token (`pk.…`) in your Mapbox account, then either set `MAPBOX_TOKEN` near the top of the search code in `index.html`, or run `localStorage.setItem('atlas.mapboxToken', 'pk.…')` in the browser console on the hosted page and reload. The same token is used for the base map, search, place-card satellite images and directions. Restrict the token to your site's URL in the Mapbox dashboard, since it is visible to anyone who loads the page. Check Mapbox's current terms and pricing before publishing; Search Box bills per session (typing plus one pick).

## Usage

### Default View
- North-up, top-down view at zoom 15

### Controls
- **Recenter**: The target button on the lower right turns follow mode back on and restores the default 2D, north-up view at zoom 15, centered on the current GPS position
- **Navigation**: Tap the right-edge tab to open or close the side panel; the right-side controls, battery and compass move alongside it. Press Escape to close it with a keyboard
- **Vehicle**: Tap the left-edge tab to open or close the left side panel; the weather display moves alongside it. Press Escape to close it with a keyboard
### Status Bar
- **Time**: Local time, updated every second and displayed in 12-hour format
- **Weather**: [MET Norway](https://api.met.no/weatherapi/locationforecast/2.0/documentation) modeled forecasts for the current GPS location, using the nearest hourly forecast and reusing each location's cached data for at least three hours. A new location is requested after moving 5 km; coordinates are rounded to two decimal places. The display is unavailable until a GPS fix is received, on request failure, or when opened via `file://`, which does not provide the site origin required by MET Norway. Use a consistent hosted HTTPS origin (or localhost for same-device testing). Temperature is in Fahrenheit for US, Liberia and Myanmar locales, otherwise Celsius. Direct requests include the site's origin, the user's IP address, and the rounded coordinates; see [MET Norway's terms](https://api.met.no/doc/TermsOfService).
- **Battery**: The charge percentage appears in black to the left of the battery icon, which fills with charge level: green while charging, red below 10%, yellow below 35%, and black otherwise. It is unavailable where the Battery Status API is unsupported (including on iOS Safari).

## Mobile Optimization

### iOS/iPadOS
- Viewport fitted to safe areas (notch/home indicator support)
- Full-screen web app mode support (`apple-mobile-web-app-capable`)
- Black translucent status bar
- Compact map controls
- No double-tap zoom or callout menus

### Performance
- GPU-accelerated MapLibre rendering
- Throttled compass updates (OS-level)
- Backdrop blur for HUD legibility
- Minimal DOM manipulation

## Permissions Required

### iOS 13+
1. **Location Services**: Tap "Allow While Using App"
2. **Motion & Orientation**: If **Enable compass** appears, tap it, then tap "OK" when prompted

### Android
- Grant via app permissions dialog

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Map tiles blank | Check the Mapbox token and its URL restrictions, and check the browser console and network for Mapbox or AWS errors |
| No location or route | Enable Location Services and browser location permission, and check the Mapbox token and network |
| Weather unavailable | Open the app from an HTTPS site or localhost, allow location access, and check network access to MET Norway |
| Location permission requested repeatedly | Use the same HTTPS URL (or localhost for same-device testing), check the browser's site permissions, and avoid private browsing |
| Compass not rotating | Use HTTPS, tap **Enable compass** if shown, and verify motion and orientation access is allowed in browser settings. A device with an absolute compass sensor is required |
| Map not loading | Ensure HTTPS protocol for page |
| Blurry terrain | Increase zoom level or reduce terrain exaggeration |

## Future Enhancements
- Offline tile caching
- AR mode integration
- Weather overlay
- Waypoint recording
