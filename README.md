# Kataster-Karte Österreich

Webkarte mit tagesaktuellem Kataster, Luftbild und Versiegelung. Eine einzige Datei (`index.html`), kein Konto und kein API-Schlüssel nötig.

## Datenquellen

| Ebene | Quelle | Lizenz |
|---|---|---|
| Grundstücke, Nummern, Gebäude und Nutzung | BEV, Vektorkacheln von kataster.bev.gv.at | CC BY 4.0 |
| Luftbild, Karten, Straßen und Namen | basemap.at | CC BY 4.0 |
| Versiegelung 2022 | ÖROK-Monitoring 2025, Bearbeitung Umweltbundesamt | CC BY 4.0 |
| Bauland Steiermark | Land Steiermark, GIS-Steiermark (Flächenwidmungsplan) | CC BY 4.0 |
| OpenStreetMap-Karte | OpenStreetMap-Mitwirkende | ODbL (Daten), CC BY-SA (Karte) |
| Suche nach Gemeinden, KGs, Grundstücken | BEV, Vektorkacheln | CC BY 4.0 |
| Adresssuche | Photon, Reserve Nominatim (OpenStreetMap) | ODbL |

## Analyse Versiegelung je Katastralgemeinde

Die KG-Grenze aus dem Kataster dient als Maske, darin werden die versiegelten Pixel gezählt (0,8 m Pixelgröße, bei großen KGs gröber). Gegenprobe: Die Auszählung für ganz Österreich ergibt 2.965 km², der amtliche Wert ist 2.961 km².

Die Karte ist nicht rechtsverbindlich.
