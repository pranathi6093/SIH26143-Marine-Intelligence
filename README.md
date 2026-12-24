# Marine Intelligence

A dashboard prototype for finding marine oil spills and working out which ship caused them, even when the ship has switched off its tracking signal.

Built as a team entry for Smart India Hackathon 2026, problem statement SIH26143. It is a front-end prototype: **all the data is made up, and there is no satellite processing or AI model in this repository yet.**

**Live demo:** https://pranathi6093.github.io/SIH26143-Marine-Intelligence/

![Command Center map showing spills, ships and Coast Guard bases around India](docs/images/command-center.jpg)

## The problem

Ships broadcast their position through a system called AIS. When a spill is found, those records can show which ships were nearby. A ship that wants to avoid blame can turn its AIS off, and then there is no record to check.

Our idea was to use radar satellite images, which can show a ship whether or not it is broadcasting. The plan is to trace the oil backwards using wind and currents, estimate each ship's size from the radar image, and rank the likely sources.

## What works today

The **Command Center** page is built:

- A map of the waters around India with 3 spills, 12 ships and 5 Coast Guard bases
- Ships with AIS switched off shown in amber, and the rest in blue
- A list of active incidents; clicking one moves the map to it and opens its details
- Popups with details for each spill, ship and base
- Buttons to show or hide the seabed, nautical, spill, ship and base layers

![Details panel for a spill where the nearby ship has AIS switched off](docs/images/incident.jpg)

The other four pages, **Spill Monitoring**, **Source Attribution**, **Drift & Risk** and **Alerts & Response**, are placeholders that describe what each one would do.

## What is simulated

- The spills, ships, bases and headline numbers are sample values written in `js/mockData.js`.
- The confidence and attribution scores are fixed values, not the output of a model.
- The "system operational" and satellite feed labels are part of the design. Nothing is connected to a live feed.

Only the map backgrounds and the clock are live.

## Tech stack

HTML, CSS and JavaScript with no build step. Leaflet for the map, with Esri, GEBCO and OpenSeaMap layers, and Lucide for icons, loaded from CDNs.

## Running it locally

```bash
git clone https://github.com/pranathi6093/SIH26143-Marine-Intelligence.git
cd SIH26143-Marine-Intelligence
python -m http.server 8080
```

Then open http://localhost:8080. It needs a local server because the JavaScript uses modules, and an internet connection for the map, icons and fonts.

## Project structure

```
index.html         Page layout for all five sections
css/style.css      Styling
js/app.js          Navigation, incident list and details panel
js/map.js          Map, markers and layer buttons
js/mockData.js     Sample data and the functions that return it
```

The pages read data only through the functions at the end of `js/mockData.js`, so a real backend can replace the sample data there.

## Next steps

- Detect spills and ships in real Sentinel-1 radar images
- Trace a spill backwards using wind and current data
- Rank the likely source ships and show the reasons on the Source Attribution page
- Build the remaining pages
