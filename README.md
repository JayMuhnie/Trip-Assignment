# Site Trip Assigner

A single-page tool for assigning site-generated trips to a study-area network for Transportation Impact Assessments.
You draw the network, mark the site accesses and O/D points, set the distribution for each Site ↔ O/D pair, then paste turning-movement volumes into the analysis sheet.

Everything runs in the browser. There is no build step and no server code. Project data stays on the user's machine, either in browser storage or in saved `.json` project files.

## Files

- `index.html`: the whole app
- `README.md`: this file

## External services the page calls

- Leaflet 1.9.4 (map library), from cdnjs.cloudflare.com
- OpenStreetMap tiles, used only when the Map toggle is on. These need the © OpenStreetMap attribution, which is shown on the map.
- Nominatim (OpenStreetMap geocoder), used only for the "Go to address" search. It's for light use, about one search per second at most.
- Geist font, from Google Fonts

## Deploy to Cloudflare Pages (Git)

1. Create a GitHub repo (e.g. `trip-assigner`) and put `index.html` and `README.md` in its root.
2. In the Cloudflare dashboard, go to **Workers & Pages** and click **Create application**. Click **Looking to deploy Pages? Get started**, then **Import an existing Git repository**.
3. Pick the repo. Under build settings, set the framework preset to **None**, leave the build command empty, and set the build output directory to `/`.
4. Click **Save and Deploy**. The site goes live at `https://<project-name>.pages.dev`.
5. To update it, push to `main` and Cloudflare redeploys automatically.

## How to use

1. **Draw:** the Intersection, Road, O/D and Site access tools (keys I, L, O, S). With the Road tool, clicking empty grid chains a new intersection. The Map button toggles an OpenStreetMap background, and the address box jumps the view to a location.
2. **Number:** intersections, O/Ds and accesses are numbered automatically. Click an intersection to change its number to match your count IDs, or to override an approach direction or turn.
3. **Trips:** on the Setup tab, enter the AM/PM inbound and outbound vehicle trips.
4. **Distribution:** on the Distribution tab, enter the % of site trips for each Site ↔ O/D pair. Hovering over a row or typing in it highlights its path on the map. Use "+ alt" to split a pair across two paths, and Regenerate paths after editing the network.
5. **Output:** set the movement column order to match your sheet, then click Copy table for Excel or Download Excel.
