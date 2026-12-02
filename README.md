**Sri Lanka Distribution Routes Map**

An interactive web-based distribution territory and route map covering 16 territories and 233 sub-routes across Sri Lanka. Built as a standalone single-file HTML application (index.html), it lets teams filter territories by region, search towns or junctions, inspect individual routes, toggle territory coverage circles, and switch between Street and Satellite views.

**Key Features**

16 Color-Coded Territories (233 Sub-Routes): Each territory uses a dedicated color across its route lines, stop markers, sidebar cards, legend pills, and coverage circle.

Territory Coverage Circles: Automatically computes a center point and bounding radius (with a 15% buffer and a 6.5 km minimum radius) around all stops in each territory. Clicking a circle zooms into that zone, and circles can be toggled on or off anytime via Circles: ON / OFF.

Region Filter Tabs: Quickly filter between:

All (16)

West/Keg (6) — Hanwella – Anurada, Kelaniya – Indika DB, Asanka – Moratuwa, Mathugama – Rohana, Kalutara – Sayura 2, Gampaha – Shanilka

South/East (5) — Rathnapura – Manjula Danushka, Ampara – Route Plan, Galle – Route Plan, Matara – Route Plan, Wellawaya – Route Plan

North/Cent (5) — Asanga Kumara (North Central), Amila Udayanga (North Western), Shashika Thilanga (Central), Shirantha (Negombo / Chilaw), Victor Stephan (Northern)

Live Search & Route Isolation: Search by town, junction, route number, or territory name with live text highlighting. Clicking any sub-route zooms into it and dims unrelated routes.

Street & Satellite Basemaps: Switch between Street Map and Satellite imagery (powered by Esri ArcGIS services; no API key required).

No Backend or Build Tools Required: Runs directly in any modern web browser (Chrome, Edge, Firefox, Safari) with an active internet connection for map tiles and CDN assets.

Running Locally

Save or copy the map code as index.html.

Double-click index.html to open it in your default browser (or open it in VS Code and run it with Live Server).

Hosting & Updating on GitHub Pages

Create a Public repository on GitHub (for example, sri-lanka-routes-map).

Upload your map file named index.html (lowercase i) to the repository root and click Commit changes.

Go to Settings > Pages, select main branch and /(root), then click Save.

Wait 1–2 minutes and open your live URL (https://<your-username>.github.io/<your-repo-name>/).

To add new territories or routes later: Keep all existing data intact, append the new entries, upload the updated index.html, and commit the changes. Your existing live link will reflect the update automatically.

Technologies Used

HTML5, CSS3 & Vanilla JavaScript (ES6+)

Leaflet.js (v1.9.4) for interactive maps, polylines, markers, popups, and coverage circles

Esri ArcGIS World Street Map & World Imagery for basemap tiles

Tailwind CSS, Lucide Icons, and Google Fonts (Inter) via CDN
