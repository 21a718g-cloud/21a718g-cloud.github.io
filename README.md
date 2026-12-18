# Walkable Singapore

Two first-person Three.js scenes. The Novena route is an interpretation, not an access or directions guide.

- [Walk from Novena MRT to the rear of Revival Centre Church](./1-novena-rcc.html)
- [Walk the wet back lane at night](./7-index.html)

## Blender source files

- **Rear tour panorama reference** (private Notion reference). The editable 41-second, 11-shot project. The packed images sit on panorama spheres and the cameras only pan. This file is visual reference, not building geometry or a depth reconstruction.
- **Editable Square 2 and RCC facade meshes** (private Notion reference). Named, editable facade and driveway geometry, aligned to the existing walk's local axes. The site uses an export of these meshes in its original Three.js renderer and keeps its original route, collisions and controls. There are no photographic surface textures.

Square 2 has stepped stone bays and a teal and blue curtain wall. The Moulmein Rise side of RCC has raked white fins, bronze screening, a glazed stair bay and recessed driveway details. The photos date from 28 June 2023. The outlines and proportions are approximations, and the simulation does not verify current visitor access.

## Reconstruction evidence

The remodel used [TiElixir/blender-anything](https://github.com/TiElixir/blender-anything) (revision `4b9a32c`) with Blender 5.0.1. Four of five marked camera views solved, but there was no independently verified scale and no landmarks met the uncertainty threshold. The assets are a visual reconstruction, not an as-built survey. [Per-object evidence and limits](./RCC-Building-Evidence.md).

## Credits

GrabMaps 360 Imagery Dataset, 2024. Retrieved from [KartaView open imagery](https://kartaview.org/landing/open-imagery). Licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). The reframed panoramas and simplified adaptations of the imagery are shared under the same license. Sources: [Square 2](https://api.kartaview.org/2.0/photo/1888811929), [rear driveway](https://api.kartaview.org/2.0/photo/1888811385), [rear facade](https://api.kartaview.org/2.0/photo/1888810873). Church footprint: [OpenStreetMap contributors](https://www.openstreetmap.org/way/261020666). The original Three.js license remains embedded in the site bundle.
