# OpenNav — Move with clarity

OpenNav is a class project prototype for navigation that makes route choices easier to compare. It shows a map, available driving alternatives, estimated time and distance, and turn-by-turn maneuvers.

## Open the project

- **App:** [index.html](index.html)
- **Presentation:** [presentation.html](presentation.html)

For a live public link, enable GitHub Pages for the main branch and root folder in **Settings → Pages**. GitHub will show the published URL on that page.

## Demo flow

1. Open the app and use the sample trip: Connaught Place, New Delhi → India Gate, New Delhi.
2. Press **Find my routes**.
3. Compare the route choices and select a route card or line on the map.
4. Review the turn-by-turn list. Try swapping the start and destination or searching for another place.
5. The location button can use the device location after the browser asks for permission.

## How it works

This is a static HTML, CSS, and JavaScript project. Leaflet displays the map; OpenStreetMap data provides map tiles and place search (Nominatim); the public OSRM demo service provides driving routes and maneuvers. No API key or app server is used.

The map and routing services are independent public services. They need an internet connection, may rate-limit requests, and may change availability. Follow their usage policies and attribution requirements before wider use.

## Current limits

This prototype does not include live traffic, closures, verified safety information, offline maps, or guaranteed arrival times. Route durations are estimates returned by the routing service. Do not present the prototype as a replacement for a production navigation system.

## Next steps

- Check provider status and show timestamps for route estimates.
- Add route preferences only where the routing provider supports them.
- Research accessibility needs and validate any accessibility features with users.
- Explore a reliable production routing and traffic data source.
