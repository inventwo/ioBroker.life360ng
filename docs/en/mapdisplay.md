![Logo](../../admin/Life360ng.svg)
### The Next Generation
[zurück zur Startseite](README.md)

(from version 1.4.0 – only the Latest version offers the full scope)
# Tab: Map Display

All settings in this tab control the visual appearance of the tracker maps. Changes take effect automatically on the next GPS update — no restart required.

---

## Map Design

Controls the overall look and feel of all tracker maps.

| Setting | Description |
|---|---|
| Page background | Background color of the map page (or from a datapoint, e.g. for theme switching) |
| Header background | Background color of the map header bar (or from a datapoint) |
| Header divider | Color of the dividing line below the header (or from a datapoint) |
| … from datapoint | Checkbox: read the color from an ioBroker state with a hex value (e.g. `#1a1a2e`); changes update the maps automatically |
| Line width (px) | Width of the route line in pixels (1–10) |
| Route opacity | Transparency of the route line (0.0 = invisible, 1.0 = fully opaque) |
| Marker opacity | Transparency of the position marker / pin (0.0 = invisible, 1.0 = fully opaque) |
| Marker size | Size factor for the position marker (0.5 = half, 1.0 = default, 2.0 = double) |

---

## Places in Map

Flag markers can be shown on the map for Life360 places and your own custom places (My Places). Each source can be configured independently.

### Life360 Places

| Setting | Description |
|---|---|
| Show Life360 places as flags | Enable/disable flag markers for Life360 cloud places |
| Flag color (Life360 places) | Color of the flag markers |
| Flag size (Life360 places) | Size factor for the flag markers (0.5–3.0) |
| Flag opacity (Life360 places) | Transparency of the flag markers (0.0 = invisible, 1.0 = fully visible) |

### Own Places (My Places)

| Setting | Description |
|---|---|
| Show own places as flags | Enable/disable flag markers for custom My Places |
| Flag color (own places) | Color of the flag markers |
| Flag size (own places) | Size factor for the flag markers (0.5–3.0) |
| Flag opacity (own places) | Transparency of the flag markers (0.0 = invisible, 1.0 = fully visible) |

---

## Family map title

| Setting | Description |
|---|---|
| Family map header name | Custom title shown in the header of the family/circle map |
