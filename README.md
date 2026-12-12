# OpenNav — Move with clarity

OpenNav is a class project prototype for navigation that makes route choices easier to compare. It shows a map, available driving alternatives, estimated time and distance, and turn-by-turn maneuvers.

## Open the project

- **Live app:** [surya-demo-sessions.github.io/Project](https://surya-demo-sessions.github.io/Project/)
- **Presentation:** [OpenNav class presentation](https://surya-demo-sessions.github.io/Project/presentation.html)
- **Source code:** [GitHub repository](https://github.com/surya-demo-sessions/Project)

## Demo flow

1. Open the app and use the sample trip: Connaught Place, New Delhi → India Gate, New Delhi.
2. Press **Find routes**.
3. Compare the route choices and select a route card or line on the map.
4. Review the turn-by-turn list. Try swapping the start and destination or searching for another place.
5. The location button can use the device location after the browser asks for permission.

## How it works

This is a static HTML, CSS, and JavaScript project. Leaflet displays the map; OpenStreetMap data provides map tiles and place search (Nominatim); the public OSRM demo service provides driving routes and maneuvers. GitHub Pages hosts the site.

The map and routing services are independent public services. They need an internet connection, may rate-limit requests, and may change availability. Follow their usage policies and attribution requirements before wider use.

## Current limits

This prototype does not include live traffic, closures, verified safety information, offline maps, or guaranteed arrival times. Route durations are estimates returned by the routing service. Do not present the prototype as a replacement for a production navigation system.

## Next steps

- Check provider status and show timestamps for route estimates.
- Add route preferences only where the routing provider supports them.
- Research accessibility needs and validate any accessibility features with users.
- Explore a reliable production routing and traffic data source.

## Contributors

| Contributor | Contribution |
|---|---|
| S. Sai Surya | Idea and backend developer |
| D. Charan Teja | Web designer |
| M. Asritha | Web theme designer |
| G. S. S. Priya | Web theme designer |
| R. Sampath Sai Sujith | what3word API |
| S. Rohil Sangeeth | Research on navigation |

## Android APK

A debug APK can be built from this repository with GitHub Actions. The workflow runs when the app or Android build setup changes on `main`, or you can start it manually from the **Actions** tab by selecting **Build OpenNav Android APK** and choosing **Run workflow**.

When the run succeeds, download the `opennav-android-apk` artifact, unzip it, and install `app-debug.apk` on an Android phone. You may need to allow your browser or file manager to install apps. This debug build is for class demonstrations and direct device testing; it is not signed for Google Play. OpenNav still needs an internet connection for its map, routing, place search, and weather services.
