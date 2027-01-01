# LEO Satellite Routing Simulator

An interactive, single-file browser simulation of a simplified low Earth orbit (LEO) satellite network. It visualizes satellite motion, ground-terminal coverage, inter-satellite links (ISLs), gateway routing, handovers, and injected failures.

**Live demo:** https://stanley0719.github.io/leo-satellite-routing-simulator/

## Run locally

No build tools, packages, or backend are required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

## Simulation controls

- **Start / pause** the simulation, or advance it one minute at a time.
- Adjust the **minimum elevation** and simulation step length.
- Drag the ground terminal to change its location.
- Take the active satellite offline for 30 simulation minutes.
- Close and reopen a ground gateway.
- Review recent events on the timeline.
- Export scenario comparisons and event records as JSON or CSV.

## Data structures and routing

- **Arrays** hold the fixed satellite and gateway collections.
- **Adjacency maps** represent active ISL connections between satellites.
- **Union-Find (disjoint-set union)** counts connected components and isolated satellites.
- **Maps** track satellite IDs, offline expiry times, and Dijkstra routing state.
- **Dijkstra's shortest-path algorithm** finds paths from reachable gateways through ISLs. A satellite is a route candidate only if it meets the elevation threshold and can reach an open gateway. Visibility alone does not guarantee service.
- **Event and history arrays** support the live event list, timeline, and report exports.

Route scoring includes an explicit handover penalty to discourage unnecessary satellite switches. Routing time is measured during each browser-side calculation.

## Model limitations

This is a teaching/demo model, not an operational satellite planner. Orbital motion, geometry, link range, and latency are simplified; the simulator does not use real ephemerides or predict actual service availability.
