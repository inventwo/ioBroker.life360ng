![Logo](../../admin/Life360ng.svg)
### The Next Generation
[zurück zur Startseite](README.md)

(ab Version 1.4.0 - nur die Latest bietet den vollen Umfang)
# Tab: Kartendarstellung

Alle Einstellungen in diesem Tab steuern das visuelle Erscheinungsbild der Tracker-Karten. Änderungen werden beim nächsten GPS-Update automatisch übernommen — kein Neustart erforderlich.

---

## Kartendesign

Steuert das allgemeine Aussehen aller Tracker-Karten.

| Einstellung | Beschreibung |
|---|---|
| Seitenhintergrund | Hintergrundfarbe der Kartenseite (oder aus Datenpunkt, z.B. für Theme-Wechsel) |
| Header-Hintergrund | Hintergrundfarbe der Kopfleiste (oder aus Datenpunkt) |
| Header-Trennlinie | Farbe der Trennlinie unterhalb der Kopfleiste (oder aus Datenpunkt) |
| … aus Datenpunkt | Checkbox: Farbe aus einem ioBroker-State lesen (`#1a1a2e` oder `rgb(30,46,36)`); Änderungen aktualisieren die Karten automatisch |
| Linienbreite (px) | Breite der Routenlinie in Pixeln (1–10) |
| Deckkraft Route | Transparenz der Routenlinie (0.0 = unsichtbar, 1.0 = voll sichtbar) |
| Deckkraft Marker | Transparenz des Positionsmarkers (0.0 = unsichtbar, 1.0 = voll sichtbar) |
| Marker Größe | Größenfaktor des Positionsmarkers (0.5 = halb, 1.0 = Standard, 2.0 = doppelt) |

---

## Orte in der Karte

Für Life360-Orte und eigene Orte (Meine Orte) können Flaggen-Marker auf der Karte angezeigt werden. Jede Quelle lässt sich unabhängig konfigurieren.

### Life360-Orte

| Einstellung | Beschreibung |
|---|---|
| Life360-Orte als Flagge anzeigen | Flaggen-Marker für Life360-Cloud-Orte ein-/ausschalten |
| Flaggenfarbe (Life360-Orte) | Farbe der Flaggen-Marker |
| Flaggengröße (Life360-Orte) | Größenfaktor der Flaggen (0.5–3.0) |
| Deckkraft Flagge (Life360-Orte) | Transparenz der Flaggen (0.0 = unsichtbar, 1.0 = voll sichtbar) |

### Eigene Orte (Meine Orte)

| Einstellung | Beschreibung |
|---|---|
| Eigene Orte als Flagge anzeigen | Flaggen-Marker für eigene Meine-Orte ein-/ausschalten |
| Flaggenfarbe (Eigene Orte) | Farbe der Flaggen-Marker |
| Flaggengröße (Eigene Orte) | Größenfaktor der Flaggen (0.5–3.0) |
| Deckkraft Flagge (Eigene Orte) | Transparenz der Flaggen (0.0 = unsichtbar, 1.0 = voll sichtbar) |

---

## Kreiskarten-Kopfzeile

| Einstellung | Beschreibung |
|---|---|
| Name in der Kreiskarten-Kopfzeile | Individueller Titel in der Kopfzeile der Familien-/Kreiskarte |
