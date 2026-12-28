# UP DARSHAN — Map Overview (Complete)

**Architecture Phase:** 1 — Architecture  
**Part:** Map  
**Sub-phase:** Map Overview  
**Status:** Design direction complete; internal map architecture is next.

## Approved map direction

- Real-world GPS-based Leaflet map.
- Satellite imagery is the default layer.
- Optional Dark Map and Street Map layers.
- The map's approved visual direction remains fixed; future work expands this map rather than redesigning it.
- Initial prototype scope: 21 UP city/district location markers, with Gonda highlighted as the focus location.
- Six premium expansion-city markers: Delhi, Jaipur, Mumbai, Kolkata, Bengaluru, and Chennai.
- These are initial location markers, not verified administrative boundary polygons or complete playable city maps.

## Shared app/map language

The map must follow the active language selected in the app. City names, labels, controls, location cards, messages, and other map UI text use the same language. Changing the app language updates the map UI without a reinstall or a separate map-language setting. Implement this through a shared localization system; translation coverage and data structure remain to be designed.

## Progressive expansion

- Add cities and regions gradually.
- Verify geographic data and map content for each expansion.
- Prioritize future additions using player requests and demand, balanced with development effort and readiness.
- An in-game city request/voting feature is a proposed future capability, not an implemented feature.

## Approved interaction direction

- Satellite / Dark / Street layer switching.
- Pan and zoom.
- Reset to the Uttar Pradesh overview.
- Focus on Gonda.
- Toggle map labels, UP locations, and premium locations.
- Select a location to view its information.
- Premium markers may show a future-access message; no payment flow is included in this overview.
- Responsive mobile layout.

## Scope boundary

This approval completes the **Map Overview** only. It does not complete the internal game-world architecture, verified district boundaries, roads, buildings, village data, playable zones, world streaming/LOD, offline map support, geospatial data licensing, or production validation.

**Next architecture task:** Map Internal Architecture — define geographic layers, city/region structure, roads, buildings and points of interest, playable zones, data sources, streaming/LOD, localization data, and the repeatable city-expansion workflow.

Coding remains gated until all four architecture parts are completed, reviewed, and explicitly approved.

## Important integration distinction

The Leaflet prototype is a real-world map overview/reference layer. The current Unity game map uses a separate in-game world system: `MainMap.unity`, `MapManager.cs`, `MapConfig.cs`, `PoiLocation.cs`, and `SpawnPoint.cs`. The current `MapConfig` describes a 500m × 500m prototype map with 4–8 player capacity. A Leaflet HTML page cannot directly replace the Unity playable 3D world or its spawn/POI/bounds logic.

Do not delete the Unity scene or gameplay map scripts until a designed and tested Unity-world replacement exists. The exact final Leaflet HTML source must be added as a separate prototype file once its complete approved source is available.
