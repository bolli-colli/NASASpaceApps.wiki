# NASA Space Apps 2026: Natural Experiment Detective

Willkommen im Projekt-Wiki für unseren Beitrag zur **NASA Space Apps Challenge 2026**, Challenge **„Be An Earth System Trend Detective!“**.

> **In einem Satz:** Ein Web-Tool, mit dem man eine Erdbeobachtungs-Variable für eine Region als Zeitreihe ansieht, den Trend berechnet, ihn auf Signifikanz prüft und optional ein Ereignis mit Test- und Kontrollregion untersucht.

Das Tool beantwortet fünf Fragen: **Was** ändert sich? **Wo**? **Wie stark**? **Ist es signifikant**? **Liegt es am Ereignis oder an der Wetterlage**?

---

## Seiten in diesem Wiki

| Seite | Inhalt | Wann lesen |
|---|---|---|
| [Specification](Specification) | Vollständige Spec: Ziel, Zielgruppe, Nutzerfluss, Anforderungen, Statistik, Variablen, Architektur, Demo-Fälle, Risiken, Zeitplan, Abgabe-Checkliste | Zuerst: die verbindliche Projektbeschreibung |
| [MOSCOW ErthDetective](MOSCOW-ErthDetective) | Priorisierung nach MoSCoW (Must / Should / Could / Won't) | Bei Entscheidungen, was als Nächstes gebaut wird |
| [Datasets and Varsity](Datasets-and-Varsity) | Datenquellen, APIs und Variablennamen (NASA GES DISC, Giovanni, AppEEARS, SWOT, NSIDC, GRACE, NOAA, MSC GeoMet u. a.) mit Endpunkten, Authentifizierung und Trend-Methodik (englisch) | Beim Bauen der Loader und bei der Variablenauswahl |
| [IdeenSammlung](IdeenSammlung) | Link zur gemeinsamen Ideensammlung (CryptPad) | Brainstorming |

---

## Projekt auf einen Blick

| | |
|---|---|
| **Challenge** | Be An Earth System Trend Detective! |
| **Leitidee** | Das Tool ist die Plattform, die Themen sind Demo-Fälle darin |
| **Zielgruppe** | Primär Schüler, Studierende und interessierte Laien; sekundär Forschende für einen ersten Blick auf eine Hypothese |
| **Anspruch** | Explorativer Screening-Helfer und Lehrwerkzeug mit reproduzierbarem Export, kein Ersatz für publikationsreife Analysen |
| **Stack** | Python 3.11+, Streamlit, Plotly, pandas/numpy/xarray, pymannkendall, scipy, statsmodels, optional earthaccess |
| **Daten** | Vorab zwischengespeichert (Parquet/CSV), damit alle Demos offline laufen |

### Demo-Fälle

1. **Hauptfall: Wolken und Aerosole rund um IMO 2020** (Schwefelgrenze im Schiffstreibstoff ab Januar 2020). Testregion ist eine stark befahrene Schifffahrtsroute, Kontrollregion eine benachbarte, wenig befahrene Meeresfläche. Variablen sind Wolken-Teilchenradius, Flüssigwasserpfad und optische Dicke (MODIS) sowie Sulfat bzw. AOD (MERRA-2).
2. **Optional: Flussbegradigung und Bodenwasser.** Bodenfeuchte (GLDAS, ERA5-Land, SMAP) und NDVI/NDWI an einem begradigten und einem mäandrierenden Flussabschnitt. Wird erst begonnen, wenn Fall 1 fertig ist.
3. **Validierung:** eine Variable mit bekanntem Trend (z. B. CO₂ aus AIRS/OCO-2 oder arktisches Meereis), um zu zeigen, dass die Pipeline ihn korrekt als signifikant erkennt.

### Statistik in Kürze

- Monatliche Gebietsmittel, Anomalien gegen die Klimatologie je Kalendermonat
- Sen's Slope und Mann-Kendall (Hamed-Rao-Korrektur für Autokorrelation), zusätzlich OLS mit Konfidenzintervall
- Ereignisanalyse als unterbrochene Zeitreihe und Differenz-von-Differenzen mit Kontrollregion, optional mit Störgrößen
- Evidenzlabel **Stark / Schwach / Keine**; nicht signifikante Ergebnisse werden genauso prominent gezeigt

Details: [Specification, Abschnitt 6](Specification#6-statistik-spezifikation).

---

## Schnellstart für das Team

1. **Earthdata-Login anlegen**: <https://urs.earthdata.nasa.gov/>. Im Profil die Anwendung *NASA GESDISC DATA ARCHIVE* freigeben, sonst schlagen Downloads mit 401/403 fehl.
2. **Giovanni ausprobieren**: <https://giovanni.gsfc.nasa.gov/giovanni/>. Variable, Region und Zeitraum wählen, Zeitreihe als CSV exportieren.
3. **Variablennamen nachschlagen** in [Datasets and Varsity](Datasets-and-Varsity). Abschnitt 0 enthält die Zuordnung Ziel → Variable, Abschnitt 1a die Variablen des GES-DISC-Tools „Hydrology Time Series“.
4. **Datenformat einhalten**: Jeder Loader liefert dasselbe DataFrame-Format, nur die Loader unterscheiden sich je Demo-Fall (siehe [Specification, Abschnitt 9](Specification#9-architektur-und-stack)).
5. **Zugangsdaten nie committen**: Tokens als Umgebungsvariablen (`EARTHDATA_TOKEN` usw.) setzen.

> **Hinweis:** Der alte GES-DISC-Dienst „Hydrology Data Rods“ (`timeseries.cgi`) ist abgeschaltet. Punkt-Zeitreihen gibt es jetzt über die Giovanni-Time-Series-API (`https://api.giovanni.earthdata.nasa.gov/timeseries`, mit Earthdata-Token).

---

## Arbeitsteilung und Zeitplan

| Rolle | Aufgaben |
|---|---|
| **Person A (Daten)** | Loader, Caching, Datenformat, Demo-Datensätze, Dokumentation der Datenquellen |
| **Person B (Statistik und Oberfläche)** | Statistikfunktionen mit Tests, Streamlit-Oberfläche, Ergebniskarte |
| **Gemeinsam** | Erklärtexte, Demo-Geschichte, Präsentation |

Den genauen Ablauf von „Vor dem Event“ bis zur Abgabe an Tag 2 enthält [Specification, Abschnitt 13](Specification#13-aufgabenteilung-und-zeitplan).

### Offene Punkte (aus der Spec)

- [ ] Prüfen, welche Wolken- und Aerosolvariablen ab 2020 als Monatsprodukt in Giovanni verfügbar sind
- [ ] Bahndrift von MODIS Terra/Aqua prüfen und als Warnung im Tool ausweisen
- [ ] Konkrete Test- und Kontrollboxen für Fall 1 festlegen
- [ ] Termin, Abgabeformat und Judging-Guide 2026 prüfen

---

## Bewertungskriterien

**Impact · Creativity · Validity · Relevance · Presentation.** Wie das Projekt diese Kriterien abdeckt, steht in der Checkliste in [Specification, Abschnitt 14](Specification#14-abgabe-checkliste-bewertungskriterien).

## Externe Links

- NASA Space Apps Challenge: <https://www.spaceappschallenge.org/>
- NASA Giovanni: <https://giovanni.gsfc.nasa.gov/giovanni/>
- NASA GES DISC: <https://disc.gsfc.nasa.gov/>
- NASA Earthdata Search: <https://search.earthdata.nasa.gov/>
- AppEEARS: <https://appeears.earthdatacloud.nasa.gov/>
- KNMI Climate Explorer (Validierung): <https://climexp.knmi.nl/>
