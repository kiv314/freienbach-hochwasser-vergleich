# Freienbach SZ – Hochwasser- & Gefahrenzonen-Vergleich (GV 11.12.2026)

Dieser Unterordner (`docs/`) enthält die vollständige, eigenständig lauffähige Web-Applikation für **GitHub Pages** ohne zusätzliche Build-Schritte oder Server-Abhängigkeiten.

## Inhalt

- [`index.html`](./index.html) – Interaktive Web-Karte (Leaflet / swisstopo Schwarz-Weiss & Luftbild, Startausschnitt Grützen, Fehlbelastete Bauzonen-Parzellen, Gemeinde-Vorlage GV 11.12.2026, hypothetischer Alternativvorschlag, kantonale Naturgefahrenkarten Alt 2018 vs. Neu 12/2025 sowie Parzellen-Statistik mit Balkendiagramm).
- [`.nojekyll`](./.nojekyll) – Deaktiviert Jekyll-Verarbeitung auf GitHub Pages.
- [`grafiken/`](./grafiken) – 6 hochauflösende Übersichtskarten und Diagramme (`01_…` bis `06_…png`).
- [`daten/`](./daten) – Auswertungs- und Parzellentabellen im CSV-Format (inkl. ÖREB-Fehlbelastung, Übergangsmatrizen, Quartiervergleich).
- [`Lizenzen/Open_Data_Lizenz_AWN_SZ.pdf`](./Lizenzen/Open_Data_Lizenz_AWN_SZ.pdf) – Open-Data-Lizenz des Kantons Schwyz (AWN).

## Publikation auf GitHub Pages (2 Varianten)

### Variante A: Gesamtes Projekt in ein GitHub-Repository pushen (empfohlen)
1. Neues Repository auf GitHub erstellen und diesen Workspace pushen (`git init`, `git add .`, `git commit`, `git push`).
   *(Hinweis: Roh-Geodaten oder grosse `.gpkg`-Dateien bei Bedarf über `.gitignore` ausschliessen; `docs/` allein ist ca. 35 MB gross.)*
2. Auf GitHub unter **Settings → Pages** unter *Build and deployment* wählen:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` → Ordner **`/docs`** → **Save**.

### Variante B: Nur den Ordner `docs/` als eigenes Website-Repository pushen
1. Den **Inhalt** von `docs/` direkt in das Hauptverzeichnis eines neuen GitHub-Repositories pushen.
2. Auf GitHub unter **Settings → Pages** wählen:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` → Ordner **`/ (root)`** → **Save**.

## Quellen & Lizenzhinweis

- **Gefahrenkarten (Alt 2018 & Neu 04.12.2025):** Amt für Wald und Natur (AWN), Kanton Schwyz (`Open Data-Lizenz Kanton SZ v2018-12-05`; neu via `geodienste.ch`).
- **Gemeinde-Vorlage:** Synoptische Darstellung Gefahrenkarte/-zonen Freienbach (R+K, Stand 2019/2020, GV 11.12.2026).
- **Kataster & Nutzungsplanung:** Amt für Geoinformation, Kanton Schwyz (`map.geo.sz.ch`).
- **Basemaps & Gemeindegrenze:** `© swisstopo`.
- **Bearbeitung & Auswertung:** Eigene Modifikation/Auswertung (Weitergabe unter Open Data-Lizenz Kanton SZ).
