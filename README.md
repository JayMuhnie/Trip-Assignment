# Trip Assignment

A single-page tool for assigning site-generated trips to a study-area network for Transportation Impact Assessments.
You draw the roads, mark the site access, set the distribution to each OD, then paste turning-movement volumes into the analysis sheet.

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

1. **Draw:** with the Draw tool (D), click to lay out roads. Click a road to add an intersection on it. Road ends at the study-area edge become ODs automatically. The Map button toggles an OpenStreetMap background.
2. **Access:** with the Access tool (A), click the road end that leads into the site, or click empty space and connect it with Draw.
3. **Intersections:** click one to change its number to match your count ID, or to override an approach direction. Turn overrides are under "Turns".
4. **Trip Gen tab:** enter the AM/PM inbound and outbound vehicle trips.
5. **Distribution tab:** enter the % for each OD. Paths are kept up to date automatically and named after their OD (Path 3A, 3B…). Click an OD to see its paths on the map or split it with "+ alt". Tick "Different % for AM and PM" if the peaks need separate distributions.
6. **Output tab:** set your movement column order once (it's remembered), then use Copy table (numbers only) or Download Excel.

To delete something, select it and press Delete, or use the red Delete button next to it.

New, Open and Save for project files are at the top right. The current sketch is also kept in the browser between visits.
