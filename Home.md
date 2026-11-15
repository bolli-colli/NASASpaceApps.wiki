# NASA Space Apps 2026: Earth Trail Detective

Willkommen im Projekt-Wiki für unseren Beitrag zur **NASA Space Apps Challenge 2026**, Challenge **„Be An Earth System Trend Detective!“**.

> **In einem Satz:** Ein Web-Tool, das Variablen aus NASA-Missionen und -Modellen per Formular auswählt, ihren Trend und dessen Signifikanz für eine oder zwei Regionen berechnet und einen Stoff wie Schwefel, Ruß oder Staub durch den Wasserkreislauf verfolgt.

Das Tool beantwortet: **Was** ändert sich? **Wo**? **Wie stark**? **Ist es signifikant?** Und: **Wie weit lässt sich die Spur verfolgen?**

> **Status (14.11.2026):** Die Spec v2 *Earth Trail Detective* ist ein Vorschlag und ersetzt nach Freigabe die v1 *Natural Experiment Detective*. Wichtigste Änderung: Die Schadstoffspur ist der Hauptfall, IMO 2020 (Schiffe und Wolken) wird ein kurzer Demo-Fall.

---

## Seiten und Dokumente

| Seite | Inhalt | Wann lesen |
|---|---|---|
| [Specification](Specification) | **Spec v2:** Problem, Zielgruppe, Erfolgskriterien, Anforderungen (MoSCoW), Statistik, Spurmodell, Variablenkatalog, Demo-Fälle, Entscheidungen, Bauplan, Verifikation, Risiken | Zuerst: die Projektbeschreibung |
| [MOSCOW ErthDetective](MOSCOW-ErthDetective) | Priorisierung nach MoSCoW, **Stand v1**. Die aktuelle Priorisierung steht in [Specification, Abschnitt 8](Specification#8-funktionale-anforderungen) | Nur als Vergleich |
| [Datasets and Varsity](Datasets-and-Varsity) | Datenquellen, APIs und Variablennamen (GES DISC, Giovanni, AppEEARS, SWOT, NSIDC, GRACE, NOAA, MSC GeoMet u. a.) mit Endpunkten, Authentifizierung und Trend-Methodik (englisch) | Beim Bauen der Loader und bei der Variablenauswahl |
| [API Endpoints](API-Endpoints) | Alle gefundenen Daten-APIs (NASA und andere): Endpunkte, Aufrufbeispiele, welche Tokens nötig sind und wo man sie bekommt, Skripte in `scripts/catalogs/`, abgeschaltete Endpunkte (englisch) | Beim Anbinden einer neuen Datenquelle |
| [Variables Guide](Variables-Guide) | Wie die Daten entstehen (Satellit, Reanalyse, Landmodell, Station), welche Statistik schon angewendet wurde und wie man jede Variable liest (englisch) | Bevor man eine Variable auswählt oder einen Trend deutet |
| ↳ [Air Pollutants and Aerosols](Variables-Air-Pollutants-and-Aerosols) | Schwefel (SO₂, Sulfat, DMS), Ruß, organischer Kohlenstoff, Staub, Seesalz, Aerosoloptik, NO₂, Formaldehyd, Ozon, CO₂, UV: Herkunft, Wirkung, Messung | Spurschritte Quelle und Luft |
| ↳ [Weather, Clouds and Radiation](Variables-Weather-Clouds-Radiation) | AIRS, MERRA-2-Meteorologie, NASA POWER, NOAA-Stationsmonate (GSOM) | Wolke und Kontext |
| ↳ [Water, Land and Ocean](Variables-Water-Land-Ocean) | Niederschlag (GPM, TRMM, GPCP), Landmodelle (GLDAS, NLDAS, FLDAS, NCA-LDAS), GRACE, Bodenfeuchte, SWOT-Flüsse und -Seen, Ozeanbiologie, Schnee-Albedo | Niederschlag, Gletscher, Fluss und Meer |
| ↳ [Soil](Variables-Soil) | SoilGrids-Karten und WoSIS-Bodenprofile | Spurschritt Boden |
| ↳ [Variables Index](Variables-Index) | Alle 3314 Variablen-IDs mit Langname, Einheit und Link zur Erklärung | Zum Nachschlagen einer ID |
| [Catalogues Index](Catalogues-Index) | Übersicht aller Kataloge (8630 Einträge): wo Daten liegen – Rechenzentren, Collections, Produkte, Kartenebenen, Stationen, Datensätze; Weg vom Katalogeintrag zu den Daten (englisch) | Beim Suchen nach einem Produkt oder einer Station |
| ↳ [NASA Collections](Catalogues-NASA-Collections) | CMR-Rechenzentren und alle Collections von GES DISC, LAADS und OB.DAAC (mit CMR- und STAC-ID) | |
| ↳ [NASA Products](Catalogues-NASA-Products) | AppEEARS-Produkte, LAADS-Archiv, OB.DAAC-Datentypen, EONET-Kategorien, Beispiel-Dateilisten | |
| ↳ [Maps and Stations](Catalogues-Maps-and-Stations) | GIBS-Kartenebenen und AERONET-Stationen mit Koordinaten | |
| ↳ [Other Providers](Catalogues-Other-Providers) | Copernicus CDS, MSC GeoMet, USGS, NOAA NCEI, EODMS | |
| [IdeenSammlung](IdeenSammlung) | Link zur gemeinsamen Ideensammlung (CryptPad) | Brainstorming |
| [Spec v2 als PDF](https://github.com/bolli-colli/NASASpaceApps/blob/main/specs/Spec_v2_Earth_Trail_Detective.pdf) | Dieselbe Spec im Haupt-Repository (`specs/`) | Zum Teilen und Ausdrucken |

---

## Projekt auf einen Blick

| | |
|---|---|
| **Challenge** | Be An Earth System Trend Detective! |
| **Leitidee** | Ein Tool, die Fälle sind Voreinstellungen (Stoff + Variablen + Regionen + Erklärtext). Statistik und Oberfläche sind für alle Fälle gleich |
| **Modi** | **Schülermodus:** geführtes Formular mit 3 bis 4 Fragen. **Forschungsmodus:** Expertenformular mit freier Variable, Bounding Box und Zeitraum |
| **Zielgruppe** | Schüler, Studierende und interessierte Laien; Forschende für einen schnellen ersten Blick |
| **Nicht für** | Publikationsreife Analysen, Echtzeit-Luftqualität oder Gesundheitswarnungen, einzelne Seen, Brunnen oder Gletscher, Prognosen |
| **Daten** | NASA-Missionen und -Modelle als Hauptquelle (MERRA-2, OMI, MODIS, AIRS, GPM, GLDAS). Offene Bodendaten nur optional zum Abgleich. Demos laufen offline aus dem Cache; der Forschungsmodus kann optional live mit eigenem Earthdata-Token abrufen |
| **Sprache** | App, Erklärtexte und Pitch englisch; Spec und Wiki deutsch |
| **Stack** | Python 3.11+, Streamlit (`st.form`), Plotly, pandas/xarray, pymannkendall, statsmodels, optional earthaccess |
| **Lizenz** | Apache-2.0 (Space-Apps-Bedingungen verlangen eine OSI-Lizenz) |

### Das Spurmodell

```text
Quelle (Verkehr, Industrie, Schiffe, Feuer, Wüste, Meer)
  → Luft → Wolke → Niederschlag / Schnee → Gletscher → Boden → Fluss / See / Meer
```

Für jeden Schritt zeigt das Tool eine **Trendkarte** mit Änderungsrate, p-Wert und Datenart (gemessen / Modell). Wo es keine Zeitreihe gibt, z. B. für Schadstoffe im Boden oder Mikroplastik in Wolken, steht ehrlich eine Karte **„Spur endet hier“**. Details stehen in [Specification, Abschnitt 10](Specification#10-variablen-spur-und-daten).

### Stoffe

| Priorität | Stoffe |
|---|---|
| **Must** | Schwefel (SO₂/Sulfat), Ruß, Staub (wichtigster Eiskeim in Wolken) |
| **Should** | Rauch/organischer Kohlenstoff, Stickstoff (NO₂) |
| **Could** | Mikroplastik (nur Meer, CYGNSS), natürliche Kontrollen (DMS, Seesalz, Vulkan-SO₂), CO als Transportmarker |
| **Won't** | Phosphor und Eisen (keine NASA-Variable); Schadstoffe in Wolkentropfen, Gletschereis oder Boden als Messwert |

### Demo-Fälle

| Fall | Inhalt | Priorität |
|---|---|---|
| **A1 „Follow the trail“** | Schwefel, Ruß und Staub: Ost-Nordamerika gegen Indien (gleicher Prozess, gegenläufiger Trend) | Must |
| **V „Check a known trend“** | CO₂ als Positivkontrolle plus synthetische Tests: Das Tool erkennt bekannte Trends und erfindet keine | Must |
| **A2 „Glaciers“** | Alpen gegen Himalaya: Ruß- und Staubdeposition, MODIS-Schneealbedo, Schnee und Abfluss | Should |
| **B „Ships and clouds“** | IMO 2020: Schifffahrtsroute gegen benachbarte Meeresfläche als Zwei-Regionen-Trendvergleich | Should |
| **Freie Wahl** | Jede Variable und Region aus dem Katalog | Must (Cache), Should (live) |

Details: [Specification, Abschnitt 11](Specification#11-demo-fälle).

### Statistik in Kürze

- Monatliche Gebietsmittel (cos-Breite-gewichtet), Anomalien gegen die Monatsklimatologie
- Sen's Slope und OLS mit 95-%-Konfidenzintervall; Mann-Kendall mit Hamed-Rao-Korrektur
- Evidenzlabel **Strong / Weak / No evidence**; „No evidence“ wird genauso prominent gezeigt
- Gegenläufige Trends werden nur so genannt, wenn beide Richtungen mindestens *Weak* sind; Spurschritte stehen nebeneinander, nicht kausal verknüpft

Details: [Specification, Abschnitt 9](Specification#9-statistik-spezifikation).

---

## Schnellstart für das Team

1. **Earthdata-Login anlegen**: <https://urs.earthdata.nasa.gov/>. Im Profil die Anwendung *NASA GESDISC DATA ARCHIVE* freigeben, sonst schlagen Downloads mit 401/403 fehl.
2. **Giovanni ausprobieren**: <https://giovanni.gsfc.nasa.gov/giovanni/>. Variable, Region und Zeitraum wählen, Zeitreihe als CSV exportieren.
3. **Variablennamen nachschlagen**: Must-Katalog in [Specification, Abschnitt 10](Specification#10-variablen-spur-und-daten). Weitere Namen und Endpunkte in [Datasets and Varsity](Datasets-and-Varsity).
4. **Datenformat einhalten**: Jeder Loader liefert ein DataFrame mit `date`, `value`, `unit`, `variable`, `product`, `version`, `region`, `substance`, `step`, `kind`, `source_url`.
5. **Zugangsdaten nie committen**: Den Token nur als Umgebungsvariable (`EARTHDATA_TOKEN`) oder in `st.secrets` ablegen.

> **Hinweis:** Der alte GES-DISC-Dienst „Hydrology Data Rods“ (`timeseries.cgi`) ist abgeschaltet. Punkt-Zeitreihen gibt es jetzt über die Giovanni-Time-Series-API (`https://api.giovanni.earthdata.nasa.gov/timeseries`, mit Earthdata-Token).

---

## Arbeitsteilung und Zeitplan

| Rolle | Aufgaben |
|---|---|
| **Person A (Daten)** | Katalog (`catalog/variables.yaml`), Loader, Cache, Demo-Daten |
| **Person B (Statistik und Oberfläche)** | Statistikkern mit Tests, Formulare, Ergebniskarte, Zwei-Regionen-Vergleich |
| **Gemeinsam** | Spuransicht, Erklärtexte, README, Pitch und Video |

| Zeit | Schritte |
|---|---|
| Sa Nachmittag | Repository, Lizenz, Datenformat und Katalog · Statistikkern mit Tests · Demo-Daten A1 laden |
| Sa Abend | Validierungsfall V bestehen lassen, dann A1 auswerten · geführtes Formular und Ergebniskarte |
| So Vormittag | Spuransicht mit „Spur endet hier“-Karten · Expertenformular |
| So Mittag | Should nach verbleibender Zeit (A2 vor B) |
| So Nachmittag | README, Erklärtexte, Pitch, Video, Abgabe |

Den vollständigen Bauplan und die Verifikation enthält [Specification, Abschnitt 13](Specification#13-bauplan-und-verifikation).

### Offene Punkte

- [ ] Spec v2 im Team freigeben
- [x] Regionsboxen für A1 und A2 festlegen (`catalog/regions.yaml`). Offen: Boxen für Demo B (Schifffahrtsroute + Vergleichsmeer), Demo B ist im Katalog noch auskommentiert
- [x] Referenzwert für den CO₂-Trend: NOAA GML, globales Wachstum 2015–2021 = 2,50 ppm/Jahr, akzeptierter Bereich 2,3–2,7 (`catalog/demos.yaml`). Die App findet 2,47 ppm/Jahr (95-%-KI 2,42–2,54). OCO-2 GEOS endet 2022-02, daher nur ~7 Jahre → Label bleibt *Weak*; für *Strong* bräuchte es ein längeres CO₂-Produkt
- [x] MERRA-2-Emissionen gegen OMI geprüft (15.11.): **nicht aktuell**. Ohio Valley SO₂ seit 2005: MERRA-2 −3 %/Dekade (nicht signifikant), OMI −64 %/Dekade (strong). Für Trends menschengemachter Schadstoffe nach ~2005 zählt OMI; der Hinweis steht jetzt auf jeder MERRA-2-Karte
- [x] Giovanni-Data-IDs geprüft: Format `<ShortName>_<Version>_<Variable>` (z. B. `OMSO2e_003_ColumnAmountSO2`), Liste unter `api.giovanni.earthdata.nasa.gov/configured-variables/`; im Cache-Aufbau genutzt
- [ ] Abgabeformat (Video/Folien) im Participant Guide 2026 prüfen
- [x] MoSCoW-Seite als „Stand v1“ archiviert (Hinweis oben auf der Seite)
- [x] Cache: MODIS-Wolken (A1) jetzt automatisch (CLDPROP, 291 Monate). Offen: MODIS-Schneealbedo (A2) läuft als AppEEARS-Auftrag

---

## Bewertungskriterien

**Impact · Creativity · Validity · Relevance · Presentation.** Wie das Projekt diese Kriterien abdeckt, steht in der Checkliste in [Specification, Abschnitt 16](Specification#16-abgabe-checkliste-bewertungskriterien).

## Externe Links

- Challenge-Seite: <https://www.spaceappschallenge.org/2026/challenges/earth-system-trend-detective/>
- Haupt-Repository: <https://github.com/bolli-colli/NASASpaceApps>
- NASA Giovanni: <https://giovanni.gsfc.nasa.gov/giovanni/>
- NASA GES DISC (Hydrology Time Series): <https://disc.gsfc.nasa.gov/information/tools?title=Hydrology%20Time%20Series>
- NASA Earthdata Search: <https://search.earthdata.nasa.gov/>
- AppEEARS: <https://appeears.earthdatacloud.nasa.gov/>
- KNMI Climate Explorer (Validierung): <https://climexp.knmi.nl/>
