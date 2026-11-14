<html><head></head><body><h1>Spec: Natural Experiment Detective</h1>
<p>NASA Space Apps Challenge 2026 · Challenge „Be An Earth System Trend Detective!“ · Team aus zwei Personen · Entwurf vom 14.11.2026</p>
<h2>1. Ziel und Leitidee</h2>
<p>Wir bauen ein Web-Tool, mit dem Nutzer eine Earth-Science-Variable für eine Region als Zeitreihe ansehen, ihren Trend berechnen und auf Signifikanz testen können. Zusätzlich können sie ein <strong>Ereignis</strong> (z. B. eine Regulierung) mit Test- und Kontrollregion untersuchen. Das Tool beantwortet fünf Fragen: Was ändert sich? Wo? Wie stark? Ist es signifikant? Liegt es am Ereignis oder an der Wetterlage?</p>
<p><strong>Leitidee:</strong> Das Tool ist die Plattform, die Themen sind Demo-Fälle darin.</p>
<ul>
<li>Hauptfall: Wolken und Aerosole rund um die Schwefelregulierung der Schifffahrt (IMO 2020)</li>
<li>Optionaler Fall: Flussbegradigung und Bodenwasser (nur wenn der Hauptfall fertig ist)</li>
<li>Validierungsfall: Treibhausgase (z. B. CO₂) mit bekanntem Trend, um die Pipeline zu prüfen</li>
</ul>
<p><strong>Anspruch:</strong> Ein explorativer Screening-Helfer und Lehrwerkzeug mit reproduzierbarem Export. Kein Ersatz für publikationsreife Analysen. Das sagen wir in Tool und Präsentation offen.</p>
<h2>2. Zielgruppe</h2>
<ul>
<li>Primär: Schüler und Studierende sowie Laien mit naturwissenschaftlichem Hintergrund (so nennt es der Challenge-Text)</li>
<li>Sekundär: Forschende, die einen schnellen ersten Blick auf eine Hypothese wollen</li>
</ul>
<h2>3. Abgleich mit den Challenge-Zielen</h2>

Challenge-Ziel | Umsetzung im Tool
-- | --
Variablen identifizieren | Kuratierte Variablenliste mit Definition, Einheit, Quelle; geführter Detektiv-Modus
Daten für eine Region holen | Regionsauswahl per Bounding Box oder Vorauswahl, vorab zwischengespeicherte Daten
Zeitreihe visualisieren | Interaktiver Plot, Anomalien, Trendlinie, Konfidenzband
Änderungsrate und Signifikanz | Sen's Slope, Mann-Kendall, OLS mit Konfidenzintervall, Klartext-Ergebnis
Zielgruppe und Demos | Einfache Erklärtexte, 3 vorbereitete Demo-Fälle, Fragenführung


<h2>14. Abgabe-Checkliste (Bewertungskriterien)</h2>
<p>Die Kriterien laut aktuellem Leitfaden sind Impact, Creativity, Validity, Relevance und Presentation (Stand 2024/2025, vor dem Event für 2026 prüfen).</p>
<ul>
<li><strong>Relevance:</strong> Alle vier Challenge-Ziele abgedeckt (siehe Abschnitt 3)</li>
<li><strong>Validity:</strong> Saisonbereinigung, Autokorrelation, Kontrollregion, ehrliche Darstellung nicht signifikanter Ergebnisse, Validierungsfall</li>
<li><strong>Creativity:</strong> Ereignisanalyse mit Kontrollregion und Störgrößen, Detektiv-Modus</li>
<li><strong>Impact:</strong> Lehrwerkzeug für die Zielgruppe plus erster Blick für Forschende, ohne Überversprechen</li>
<li><strong>Presentation:</strong> Funktionierende Demo aus zwischengespeicherten Daten, klare Geschichte (Problem, Lösung, Warum wichtig), öffentliches Repository, mindestens ein halber Tag eingeplant</li>
</ul></body></html># Spec: Natural Experiment Detective

NASA Space Apps Challenge 2026 · Challenge „Be An Earth System Trend Detective!“ · Team aus zwei Personen · Entwurf vom 14.11.2026

## 1. Ziel und Leitidee

Wir bauen ein Web-Tool, mit dem Nutzer eine Earth-Science-Variable für eine Region als Zeitreihe ansehen, ihren Trend berechnen und auf Signifikanz testen können. Zusätzlich können sie ein **Ereignis** (z. B. eine Regulierung) mit Test- und Kontrollregion untersuchen. Das Tool beantwortet fünf Fragen: Was ändert sich? Wo? Wie stark? Ist es signifikant? Liegt es am Ereignis oder an der Wetterlage?

**Leitidee:** Das Tool ist die Plattform, die Themen sind Demo-Fälle darin.

- Hauptfall: Wolken und Aerosole rund um die Schwefelregulierung der Schifffahrt (IMO 2020)
- Optionaler Fall: Flussbegradigung und Bodenwasser (nur wenn der Hauptfall fertig ist)
- Validierungsfall: Treibhausgase (z. B. CO₂) mit bekanntem Trend, um die Pipeline zu prüfen

**Anspruch:** Ein explorativer Screening-Helfer und Lehrwerkzeug mit reproduzierbarem Export. Kein Ersatz für publikationsreife Analysen. Das sagen wir in Tool und Präsentation offen.

## 2. Zielgruppe

- Primär: Schüler und Studierende sowie Laien mit naturwissenschaftlichem Hintergrund (so nennt es der Challenge-Text)
- Sekundär: Forschende, die einen schnellen ersten Blick auf eine Hypothese wollen

## 3. Abgleich mit den Challenge-Zielen

| Challenge-Ziel | Umsetzung im Tool |
|---|---|
| Variablen identifizieren | Kuratierte Variablenliste mit Definition, Einheit, Quelle; geführter Detektiv-Modus |
| Daten für eine Region holen | Regionsauswahl per Bounding Box oder Vorauswahl, vorab zwischengespeicherte Daten |
| Zeitreihe visualisieren | Interaktiver Plot, Anomalien, Trendlinie, Konfidenzband |
| Änderungsrate und Signifikanz | Sen's Slope, Mann-Kendall, OLS mit Konfidenzintervall, Klartext-Ergebnis |
| Zielgruppe und Demos | Einfache Erklärtexte, 3 vorbereitete Demo-Fälle, Fragenführung |

## 4. Nutzerfluss

1. **Einstieg:** Modus wählen: Detektiv-Modus (3 bis 4 Fragen), Expertenmodus oder Demo.
2. **Variable wählen:** Kurzdefinition, Einheit und Datenquelle werden angezeigt.
3. **Region und Zeitraum wählen:** Vorauswahl oder Bounding Box.
4. **Analyse:** Zeitreihe, Saisonbereinigung, Trend mit Signifikanz.
5. **Optional Ereignis:** Datum, Testregion, Kontrollregion, Störgrößen wählen.
6. **Ergebnis:** Ergebniskarte mit Klartext, Effektgröße, Konfidenzintervall, Warnhinweisen und Export (CSV, PNG, Methodenbericht).

## 5. Funktionale Anforderungen

### Must have

- M1: Kuratierte Variablenliste (5 bis 8 Variablen) mit verständlicher Definition
- M2: Regionsauswahl (vordefiniert oder Bounding Box)
- M3: Laden monatlicher Zeitreihen für Variable und Region (mindestens 15 Jahre, wo verfügbar)
- M4: Zeitreihen-Plot
- M5: Saisonbereinigung (Anomalien relativ zum Monatsmittel)
- M6: Linearer Trend mit Änderungsrate (Einheit pro Jahr und pro Dekade)
- M7: Signifikanztest (Mann-Kendall, zusätzlich Steigungstest) mit p-Wert und klarer Aussage signifikant ja oder nein
- M8: Ereignisanalyse: Vorher/Nachher-Test mit Test- und Kontrollregion (Differenz-von-Differenzen)
- M9: Klartext-Ergebnis zu Was, Wo, Wie viel, Signifikant, inklusive Hinweis „Korrelation, keine Ursache“

### Should have

- S1: Zwei bis drei vorbereitete Demo-Fälle, per Klick ladbar
- S2: Autokorrelationskorrektur der Signifikanz
- S3: Störgrößen (Temperatur, Feuchte, Meeresoberflächentemperatur) als Kontrollvariablen
- S4: Konfidenzintervall der Steigung im Plot
- S5: Detektiv-Modus mit geführten Fragen
- S6: Hinweis bei zu kurzer Zeitreihe („mit mehr Jahren könnte der Trend signifikant werden“)
- S7: Validierung eines Ergebnisses gegen eine externe Referenz
- S8: Export als CSV, PNG und kurzer Methodenbericht

### Could have

- C1: Screening vieler Variablenpaare mit Korrektur für Mehrfachtests (Benjamini-Hochberg)
- C2: Räumliche Trendkarte
- C3: Automatische Anbindung an NASA Earthdata (earthaccess) statt vorab geladener Daten
- C4: KI-gestützte Variablenempfehlung per Freitext
- C5: Zeitverzögerte Korrelation (Lag) zwischen zwei Variablen
- C6: Docker-Image

### Won't have (diesmal)

- Eigene Datenbank, Grafana
- Forecasting (ARIMA o. Ä.)
- Echtzeit- und Stundendaten
- Java-Backend

## 6. Statistik-Spezifikation

**Vorverarbeitung**

- Monatliche Zeitreihe je Variable und Region (Gebietsmittel über die Bounding Box)
- Anomalien: Wert minus Klimatologie des jeweiligen Kalendermonats
- Fehlende Werte werden markiert, nicht interpoliert; Warnung ab einem Anteil von mehr als 10 %

**Trendanalyse (ohne Ereignis)**

- Sen's Slope als robuste Änderungsrate, Mann-Kendall als Signifikanztest (Bibliothek pymannkendall)
- Zusätzlich lineare Regression (scipy linregress oder statsmodels OLS) mit Konfidenzintervall der Steigung
- Autokorrelation: Mann-Kendall mit Korrektur (Hamed-Rao-Variante) als Standard, Hinweis wenn die Ergebnisse abweichen
- Signifikanzniveau 5 %; angezeigt werden immer p-Wert, Effektgröße und Konfidenzintervall

**Ereignisanalyse**

- Unterbrochene Zeitreihe: Modell mit Achsenabschnitt, Trend, Sprung am Ereignis und Steigungsänderung (statsmodels OLS mit autokorrelationsrobusten Standardfehlern)
- Differenz-von-Differenzen: Die Reihe der Kontrollregion wird von der Reihe der Testregion abgezogen, dann wird die unterbrochene Zeitreihe auf die Differenzreihe angewendet
- Störgrößen: Optional als zusätzliche Regressoren (z. B. Meeresoberflächentemperatur, Feuchte); Ergebnis wird mit und ohne Störgrößen gezeigt
- Mindestlänge: Warnung bei weniger als 36 Monaten vor oder nach dem Ereignis

**Ergebnislogik (Evidenzlabel)**

- Stark: signifikant in Test-Differenz, Konfidenzintervall schließt 0 aus, Ergebnis robust gegenüber Störgrößen
- Schwach: signifikant nur in einer Spezifikation oder Konfidenzintervall nahe 0
- Keine: nicht signifikant (wird ebenso prominent angezeigt wie ein signifikantes Ergebnis)
- Jede Ergebniskarte nennt Annahmen und Grenzen (Rastergröße, Modelldaten, Wetterlage)

**Mehrfachtests (Could)**

- Beim Screening vieler Paare werden p-Werte per Benjamini-Hochberg korrigiert und als solche gekennzeichnet

## 7. Variablen, Zusammenhänge und Daten

### 7.1 Wie alles zusammenhängt

Schiffe stoßen Schwefel- und Stickstoffverbindungen aus, daraus entstehen Aerosole, diese verändern Tröpfchen und Helligkeit der Wolken; Wetterlage und Treibhausgase bilden den Hintergrund. Das ist unsere Arbeitshypothese. Die Ereignisanalyse prüft sie, sie wird nicht vorausgesetzt.

Die Treibhausgase haben drei Rollen:

1. **Negativkontrolle:** CO₂ und CH₄ sind großräumig gleichmäßig verteilt. Am Schifffahrtsweg darf sich 2020 gegenüber der Kontrollregion kein Sprung zeigen. Zeigt das Tool dort einen, stimmt die Methode nicht.
2. **Hintergrund:** Wasserdampf und Temperatur ändern sich langsam mit der Erwärmung und beeinflussen Wolken. Sie gehen als Störgrößen in die Analyse ein.
3. **Validierung:** CO₂ steigt fast überall deutlich. Das Tool muss diesen bekannten Trend als signifikant erkennen.

Der optionale Flussfall folgt einer eigenen Kette (Begradigung, Aueanbindung, Bodenwasser). Er teilt mit dem Hauptfall nur die Statistik und die Oberfläche.

### 7.2 Variablenkatalog

Das Minimalset (Must) umfasst sieben Variablen pro Region: Tropfenradius, optische Dicke und Flüssigwasserpfad der Wolken (MODIS), Sulfat-AOD (MERRA-2), Meeresoberflächentemperatur und Stabilität der unteren Troposphäre als Störgrößen sowie CO₂ als Negativkontrolle. Alles Weitere ist Erweiterung. Variablennamen sind sinngemäß angegeben; Name, Zeitraum und Verfügbarkeit bis heute sind in der Giovanni-Variablenliste zu prüfen.

**Wolken (Zielgrößen)**

| Variable | Produkt | Einheit | Rolle | Priorität |
|---|---|---|---|---|
| Effektiver Tropfenradius, flüssige Wolken | MODIS Atmosphere Monatsprodukt (MOD08_M3 Terra, MYD08_M3 Aqua) | µm | Hauptzielgröße; sinkt erwartungsgemäß bei mehr Aerosol | Must |
| Optische Dicke, flüssige Wolken | MODIS | ohne Einheit | Maß für die Helligkeit der Wolke | Must |
| Flüssigwasserpfad | MODIS (Cloud Water Path, flüssig) | g/m² | gleicht eine Radiusänderung aus oder verstärkt sie | Must |
| Wolkenanteil | MODIS | % | Häufigkeit der Wolken; hängt stark von der Wetterlage ab | Should |
| Reflektierte Sonnenstrahlung am Oberrand der Atmosphäre | CERES | W/m² | Wirkung auf die Strahlungsbilanz | Should |
| Tröpfchenzahl (abgeleitet) | aus Radius und optischer Dicke berechnet, Näherung für einschichtige Flüssigwolken | cm⁻³ | direktester Hinweis auf Aerosoleinfluss; Unsicherheit nennen | Could |
| Phase (Eis- und Flüssiganteil) | MODIS | % | nur für eine Arktis-Variante mit Meereis | Could |

**Aerosole und Vorläufergase (Erklärungsgrößen)**

| Variable | Produkt | Einheit | Rolle | Priorität |
|---|---|---|---|---|
| Sulfat, Extinktions-AOD bei 550 nm | MERRA-2 Aerosol-Monatsprodukt (M2TMNXAER) | ohne Einheit | Hauptaerosol aus Schiffsschwefel | Must |
| Sulfat, Oberflächenkonzentration | MERRA-2 | µg/m³ | Gegenprobe zur Sulfat-AOD | Should |
| Gesamt-AOD bei 550 nm | MERRA-2 und MODIS | ohne Einheit | Gesamtmaß; Vergleich Modell gegen Messung | Should |
| Seesalz, Staub, Ruß, organischer Kohlenstoff | MERRA-2 | ohne Einheit | Vergleichsarten, die nicht vom Schiffsschwefel abhängen | Could |
| Schwefeldioxid, Gesamtsäule | OMI (Aura), MERRA-2 | DU | Vorläufergas von Sulfat | Could |
| Stickstoffdioxid, troposphärische Säule | OMI | Moleküle/cm² | zeigt die Schifffahrtswege und bestätigt den Verkehr | Could |

**Treibhausgase (Hintergrund, Negativkontrolle, Validierung)**

| Variable | Produkt | Einheit | Rolle | Priorität |
|---|---|---|---|---|
| CO₂ | OCO-2 (ab 2014), AIRS (ab 2002, Laufzeit bis heute prüfen) | ppm | Negativkontrolle und Validierung des Trendtests | Must |
| Wasserdampf, Gesamtsäule | AIRS, MERRA-2 | kg/m² | Treibhausgas und Störgröße, Rohstoff der Wolken | Should |
| CH₄ | AIRS | ppb | zweite Negativkontrolle | Could |
| Ozon, Gesamtsäule | OMI, AIRS | DU | Hintergrund | Could |
| Lachgas | MLS (Aura) | ohne Einheit | nur bei verbleibender Zeit | Could |

**Störgrößen (Wetterlage)**

| Variable | Produkt | Einheit | Rolle | Priorität |
|---|---|---|---|---|
| Meeresoberflächentemperatur | MERRA-2 Oberflächentemperatur über dem Ozean oder NOAA OISST | K | steuert Verdunstung und Wolkenbildung | Must |
| Stabilität der unteren Troposphäre (LTS oder EIS) | aus MERRA-2 Temperatur bei 700 hPa und an der Oberfläche berechnet | K | wichtiger Steuerfaktor tiefer Meereswolken | Must |
| Feuchte (2 m oder 700 hPa) | MERRA-2 | kg/kg | Rohstoff der Wolken | Should |
| Vertikalbewegung bei 700 hPa | MERRA-2 | Pa/s | Absinken oder Aufsteigen der Luft | Could |
| Windgeschwindigkeit in 10 m | MERRA-2 | m/s | Seesalzbildung und Durchmischung | Could |
| Niederschlag | GPM IMERG | mm/Monat | wäscht Aerosole aus der Luft | Could |

**Optional: Flussfall (erst nach Fertigstellung von Fall 1)**

| Variable | Produkt | Einheit | Rolle | Priorität |
|---|---|---|---|---|
| Sinuosität (Lauflänge geteilt durch Luftlinie) | RivWidthCloud oder rivMAP auf Landsat oder Sentinel-2, vorab berechnet | ohne Einheit | Gruppenmerkmal: begradigt oder mäandrierend | Optional |
| Bodenfeuchte | GLDAS, SMAP oder ERA5-Land | m³/m³ | Zielgröße | Optional |
| NDVI oder NDWI | MODIS über AppEEARS | ohne Einheit | feiner aufgelöster Feuchteindikator im Umfeld | Optional |
| Niederschlag | GPM IMERG | mm/Monat | Kontrolle | Optional |
| Bodentyp und hydraulische Kennwerte | SoilGrids, EU-SoilHydroGrids | ohne Einheit | Kontrolle | Optional |
| Abfluss und Pegelstand | eHYD (Österreich), GRDC | m³/s | Zusatzindikator | Optional |

**Gemeinsames Datenformat (Schnittstelle zwischen Daten und Analyse)**

Ein DataFrame mit den Spalten: `date` (Monatsanfang), `value`, `variable`, `region`, `unit`, `source`.

**Quellen (alle vor der Nutzung auf Verfügbarkeit und Zeitraum prüfen)**

- Giovanni und GES DISC: Zeitreihen und CSV-Export für MODIS-Atmosphere (Wolkenphase, Teilchenradius, optische Dicke, Wasserpfad), MERRA-2 (Aerosolarten, Feuchte, Temperatur), GLDAS (Bodenfeuchte), GPM (Niederschlag), AIRS (Treibhausgase, Wasserdampf)
- AppEEARS: MODIS-NDVI und weitere Landprodukte
- Hydrology Time Series (GES DISC): hydrologische Variablen
- NOAA CDO und KNMI Climate Explorer: Gegenprobe und Validierung
- Für den Flussfall zusätzlich: RivWidthCloud oder rivMAP (Sinuosität), SoilGrids (Bodeneigenschaften)

**Datenhaltung:** Vorab geladene Demo-Datensätze als Parquet oder CSV im Repository unter `/data`. Kein Live-Abruf während der Präsentation.

## 8. Zusammenhänge im Detail

Die Kernkette: Weniger Schwefel im Schiffstreibstoff senkt Schwefeldioxid und Sulfat über den Schifffahrtsrouten, weniger Aerosolkeime führen zu weniger, größeren Wolkentröpfchen, und das verändert Helligkeit und Wassergehalt der Wolken. Die Wetterlage wirkt gleichzeitig auf Wolken und Aerosole und muss herausgerechnet werden. Treibhausgase wirken nur langsam und indirekt, Wasserdampf ist zugleich Rohstoff der Wolken und Treibhausgas.

Die Literatur stützt die Kette teilweise: Über dem östlichen Nordatlantik fand eine [[Studie nach IMO 2020](https://acp.copernicus.org/articles/26/1041/2026/acp-26-1041-2026.html)](https://acp.copernicus.org/articles/26/1041/2026/acp-26-1041-2026.html) weniger Kondensationskeime, weniger und größere Tröpfchen, aber auch mehr Flüssigwasser, sodass sich die optische Dicke nicht signifikant änderte. Über Schifffahrtsrouten im Indischen Ozean und Südchinesischen Meer gingen laut einer [[weiteren Studie](https://acp.copernicus.org/articles/25/2937/2025/acp-25-2937-2025.html)](https://acp.copernicus.org/articles/25/2937/2025/acp-25-2937-2025.html) Tröpfchenzahl und Blitze zurück.

```mermaid
flowchart LR
  A["Schiffstreibstoff: Schwefel 3,5 % auf 0,5 % (Jan 2020)"] --> B["Sulfat und SO₂: weniger Partikel und Gas über den Routen"]
  B --> C["Wolkentröpfchen: weniger, aber größer (Anzahl, Radius)"]
  C --> D["Wolkenhelligkeit: optische Dicke, Albedo sinkt ggf."]
  L["Flüssigwasser: kann steigen und gleicht Effekt aus"] --> D
  W["Wetterlage: Meerestemperatur, Feuchte, Stabilität, Wind"] -->|Transport, Auswaschung| B
  W -->|Wolkenbildung| C
  W --> L
  G["CO₂ und Methan: wirken langsam, indirekt, Negativkontrolle 2020"] -->|Temperatur, Feuchte| W
  V["Wasserdampf: Rohstoff der Wolken, zugleich Treibhausgas"] -->|Feuchte| W
```

Lesart: Die Kernkette läuft von links nach rechts; Wetterlage, CO₂/Methan und Wasserdampf wirken von außen und werden herausgerechnet. Jeder Pfeil ist eine Hypothese; Abschnitt 8.1 nennt Evidenz und Test.

### 8.1 Beziehungen im Detail

Jede Beziehung ist eine Hypothese, die das Tool mit einem eigenen Test prüft; die Evidenzspalte nennt, was die Literatur dazu sagt.

| Nr. | Ursache | Wirkung | Erwartung nach IMO 2020 | Evidenz | Prüfung im Tool |
|---|---|---|---|---|---|
| 1 | Weniger Schwefel im Treibstoff | Weniger SO₂ und Sulfat über den Routen | sinkt | plausibel, direkt mit der Regelung verbunden (eigene Einschätzung) | Sprung und Trend von Sulfat und SO₂, Testregion minus Kontrollregion |
| 2 | Weniger Sulfat, weniger Kondensationskeime | Weniger, größere Tröpfchen (Nd sinkt, Radius steigt) | Radius steigt | in Studien beobachtet | Sprung in Radius und Nd, Aerosol als Erklärungsvariable, Verzögerung 0 bis 2 Monate |
| 3 | Größere Tröpfchen | Optische Dicke und Helligkeit sinken, wenn der Wassergehalt gleich bleibt | sinkt, kann aber durch mehr Flüssigwasser ausgeglichen werden | uneinheitlich | Optische Dicke und LWP getrennt testen |
| 4 | Wetterlage (SST, Feuchte, Stabilität, Wind) | Wolkenanteil, LWP und Aerosoltransport ändern sich gleichzeitig | kein Ereignis | stark | Störgrößen als Regressoren, Kontrollregion, Ergebnis mit und ohne |
| 5 | Treibhausgase (CO₂, CH₄) | Langsame Erwärmung und Feuchteänderung, damit indirekt Wolken | kein Sprung 2020 erwartet | schwach und indirekt | Negativkontrolle (kein Sprung 2020) und Validierungsfall (Trend) |
| 6 | Wasserdampf | Rohstoff der Wolken; als Treibhausgas eine Rückkopplung | kein Ereignis | physikalisch klar, regional verschieden stark | Kontrollvariable |
| 7 | Niederschlag | Wäscht Aerosole aus und beeinflusst die Lebensdauer der Wolken | kein Ereignis | unsicher | Kontrollvariable, optional verzögerte Korrelation |
| 8 | Modul C: Niederschlag, Bodenfeuchte, Vegetation | Begradigung verändert Speicherung und Anbindung der Aue | offen | Studien widersprechen sich | Sinuosität als Gruppenmerkmal, Niederschlag als Kontrolle |

## 9. Architektur und Stack

- Sprache: Python 3.11 oder neuer
- Oberfläche: Streamlit
- Plots: Plotly
- Verarbeitung: pandas, numpy, optional xarray
- Statistik: pymannkendall, scipy, statsmodels
- Optional: earthaccess für Datenabruf
- Umgebung: uv oder venv mit `requirements.txt`

**Projektstruktur (Vorschlag)**

```
repo/
  app.py                 # Streamlit-Einstieg
  data/                  # vorab geladene Zeitreihen (Parquet/CSV)
  loaders/               # ein Modul pro Demo-Fall (gleiches DataFrame-Format)
  stats/                 # Anomalien, Trend, Mann-Kendall, Ereignisanalyse
  ui/                    # Seiten, Plots, Ergebniskarte
  content/               # Variablendefinitionen und Erklärtexte
  tests/                 # Tests für die Statistikfunktionen
  README.md
```

**Prinzip:** Nur die Loader unterscheiden sich je Demo-Fall. Statistik und Oberfläche sind für alle Fälle identisch.

## 10. Demo-Fälle

**Fall 1 (Hauptfall): Wolken und Aerosole, Ereignis IMO 2020**

- Ereignis: Absenkung des erlaubten Schwefelgehalts im Schiffstreibstoff von 3,5 % auf 0,5 % im Januar 2020
- Testregion: stark befahrene Schifffahrtsroute; Kontrollregion: benachbarte wenig befahrene Meeresfläche (konkrete Boxen noch festzulegen)
- Variablen: Teilchenradius, Flüssigwasserpfad und optische Dicke der Wolken (MODIS), Sulfat oder Aerosoloptische Dicke (MERRA-2)
- Störgrößen: Meeresoberflächentemperatur, Feuchte
- Erwartung: offen; die Literatur ist uneinheitlich, ein nicht signifikantes Ergebnis ist zulässig und wird ehrlich angezeigt

**Fall 2 (optional): Flussbegradigung und Bodenwasser**

- Frage: Unterscheiden sich Bodenfeuchte und Vegetationsfeuchte im Umfeld eines begradigten und eines mäandrierenden Flussabschnitts in Niveau und Trend? Richtung offen.
- Ein Flusspaar mit ähnlichem Klima und Boden; Sinuosität vorab berechnet
- Variablen: Bodenfeuchte (GLDAS, ERA5-Land oder SMAP), NDVI oder NDWI als feinerer Indikator; Kontrolle: Niederschlag, Bodentyp
- Grenze: Rasterdaten sind für schmale Uferstreifen grob; das steht im Ergebnistext

**Fall 3 (Validierung): Variable mit bekanntem Trend**

- Beispiel: Treibhausgas-Konzentration (z. B. CO₂ oder Methan aus AIRS oder OCO-2) oder Meereisrückgang in der Arktis
- Zweck: Zeigen, dass die Pipeline einen bekannten, deutlichen Trend korrekt als signifikant erkennt; Vergleich mit KNMI Climate Explorer oder einer Literaturangabe

## 11. Nicht-funktionale Anforderungen

- Alle Demo-Fälle laufen ohne Internetzugang aus zwischengespeicherten Daten
- Antwortzeit pro Analyse unter 5 Sekunden bei Monatsdaten
- Alle Statistikfunktionen haben Tests mit bekannten Beispielen
- Quellcode öffentlich und mit README (Installation, Start, Datenquellen, Grenzen)
- Erklärtexte in einfacher Sprache, Fachbegriffe mit Kurzdefinition
- Datenquellen und Lizenzen im Tool angegeben; Nutzungsbedingungen externer Quellen werden eingehalten

## 12. Risiken und offene Punkte

- **Variablenverfügbarkeit:** Es ist zu prüfen, welche Wolkenvariablen (Tröpfchenzahl, Wasserpfad, Teilchenradius) und Aerosolarten in Giovanni für 2020 bis heute als Monatsprodukt verfügbar sind
- **Sensordrift:** Meines Wissens driften die Umlaufbahnen von MODIS Terra und Aqua seit einigen Jahren; das kann einen Vorher/Nachher-Vergleich um 2020 stören und ist zu prüfen und im Tool als Warnung auszuweisen
- **Kleiner Effekt:** Der IMO-Effekt kann im Rauschen untergehen; nicht signifikante Ergebnisse müssen genauso gut präsentierbar sein
- **Wetterlage:** Wolken hängen stark von der Wetterlage ab; ohne Kontrollregion und Störgrößen ist das Ergebnis nicht belastbar
- **Flussfall:** Passendes Flusspaar und Sinuosität sind aufwendig; Fall 2 wird erst begonnen, wenn Fall 1 fertig ist
- **Modelldaten:** MERRA-2-Aerosole sind modelliert, nicht direkt gemessen; im Ergebnistext nennen
- **Offen:** Genauer Termin und Abgabeformat des Events (z. B. Video, Projektseite), Judging & Awards Guide 2026 auf Änderungen prüfen, Anforderungen an öffentlichen Code

## 13. Aufgabenteilung und Zeitplan

**Person A (Daten):** Loader, Caching, Datenformat, Demo-Datensätze, Datenquellen-Dokumentation

**Person B (Statistik und Oberfläche):** Statistikfunktionen mit Tests, Streamlit-Oberfläche, Ergebniskarte

**Gemeinsam:** Erklärtexte, Demo-Geschichte, Präsentation

| Phase | Inhalt |
|---|---|
| Vor dem Event | Earthdata-Login, Giovanni ausprobieren, Regionen und Variablen für Fall 1 festlegen, Datenformat vereinbaren, Repository anlegen |
| Tag 1 Vormittag | A: Fall-1-Daten als CSV laden und in das Datenformat bringen. B: Anomalien, Trend und Mann-Kendall auf Dummy-Daten |
| Tag 1 Nachmittag | Zusammenstecken; erste Zeitreihe mit Trend und p-Wert in Streamlit |
| Tag 1 Abend | Ereignisanalyse mit Kontrollregion; Validierungsfall 3 |
| Tag 2 Vormittag | Ergebniskarte mit Klartext und Warnhinweisen; Störgrößen; Detektiv-Modus |
| Tag 2 Mittag | Fall 2 (nur wenn Fall 1 vollständig fertig); sonst Politur |
| Tag 2 Nachmittag | README, Tests, Demo-Daten prüfen, Präsentation und Video, Abgabe |

## 14. Abgabe-Checkliste (Bewertungskriterien)

Die Kriterien laut aktuellem Leitfaden sind Impact, Creativity, Validity, Relevance und Presentation (Stand 2024/2025, vor dem Event für 2026 prüfen).

- **Relevance:** Alle vier Challenge-Ziele abgedeckt (siehe Abschnitt 3)
- **Validity:** Saisonbereinigung, Autokorrelation, Kontrollregion, ehrliche Darstellung nicht signifikanter Ergebnisse, Validierungsfall
- **Creativity:** Ereignisanalyse mit Kontrollregion und Störgrößen, Detektiv-Modus
- **Impact:** Lehrwerkzeug für die Zielgruppe plus erster Blick für Forschende, ohne Überversprechen
- **Presentation:** Funktionierende Demo aus zwischengespeicherten Daten, klare Geschichte (Problem, Lösung, Warum wichtig), öffentliches Repository, mindestens ein halber Tag eingeplant