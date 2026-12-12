# OffGrid Kit data packs

Downloadable content for the OffGrid Kit app: offline maps, routing and place search, and offline
Wikipedia libraries. The app's catalog lists every pack with its size and SHA-256. Packs are attached
to this repository's **Releases**, one release per pack version (tag `<pack id>-v<version>`).

| Kind | Files | Source and license |
|---|---|---|
| Map (`map.*`) | `map.pmtiles`, `routing.tar`, `places.sqlite` | Map data © OpenStreetMap contributors, ODbL 1.0 (https://www.openstreetmap.org/copyright). Basemap tiles built with Protomaps; routing tiles built with Valhalla. |
| Wiki (`wiki.*`) | `articles.sqlite` | Wikipedia articles via Kiwix ZIM files. Text © Wikipedia contributors, CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/). Articles were cleaned (navigation, references and images removed). |

The packs are derived databases. Under ODbL, the map packs are made available under the same license;
under CC BY-SA, the wiki packs are shared under CC BY-SA 4.0.

The medical content is for reference only and is not medical advice. In an emergency, call your local
emergency number.

Formats: see the pack specification in the app's source repository (`shared/specs/pack-format.md`).
