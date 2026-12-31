# Kataster-Karte Österreich

Webkarte mit tagesaktuellem Kataster, Luftbild und Versiegelung. Eine einzige Datei (`index.html`), kein Konto und kein API-Schlüssel nötig.

## Datenquellen

| Ebene | Quelle | Lizenz |
|---|---|---|
| Grundstücke, Nummern, Gebäude und Nutzung | BEV, Vektorkacheln von kataster.bev.gv.at | CC BY 4.0 |
| Luftbild, Karten, Straßen und Namen | basemap.at | CC BY 4.0 |
| Versiegelung 2022 | ÖROK-Monitoring 2025, Bearbeitung Umweltbundesamt | CC BY 4.0 |
| Bauland Steiermark | Land Steiermark, GIS-Steiermark (Flächenwidmungsplan) | CC BY 4.0 |
| Luftbilder Steiermark nach Jahr, Infrarotbilder | Land Steiermark, data.steiermark.gv.at | CC BY 4.0 |
| OpenStreetMap-Karte | OpenStreetMap-Mitwirkende | ODbL (Daten), CC BY-SA (Karte) |
| Suche nach Gemeinden, KGs, Grundstücken | BEV, Vektorkacheln | CC BY 4.0 |
| Adresssuche | Photon, Reserve Nominatim (OpenStreetMap) | ODbL |

## Analyse Versiegelung je Katastralgemeinde

Die KG-Grenze aus dem Kataster dient als Maske, darin werden die versiegelten Pixel gezählt (0,8 m Pixelgröße, bei großen KGs gröber). Gegenprobe: Die Auszählung für ganz Österreich ergibt 2.965 km², der amtliche Wert ist 2.961 km².

## Entwicklung der Versiegelung (nur Steiermark, Schätzung)

Ausgangspunkt sind die amtlich versiegelten Flächen 2022. In den Infrarot-Luftbildern des Landes ab 2008 wird geprüft, bis wann sie noch offen waren. Offen heißt: bewachsen, offener Boden oder kahl und glatt wie ein Feld, das später wieder bewachsen war. Abgeerntete Äcker zählen dadurch als unversiegelt.

Zusätzlich werden Felder und Wiesen markiert, die im amtlichen Datensatz 2022 unversiegelt sind, im jüngsten Flug (2022-2024) aber verbaut oder Baustelle. Beispiel: Grundstück 335/28, KG 63109 Baierdorf.

Grenzen: Kleine Flächen fehlen, Bäume, Schatten und trockene Wiesen können stören, entsiegelte Flächen werden nicht erfasst. Es sind keine amtlichen Zahlen.

Die Karte ist nicht rechtsverbindlich.
