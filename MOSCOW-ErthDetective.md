> **Archiviert – Stand v1 (*Natural Experiment Detective*).** Diese Priorisierung gilt nicht mehr.
> Die aktuelle MoSCoW-Liste für v2 *Earth Trail Detective* steht in
> [Specification, Abschnitt 8](Specification#8-funktionale-anforderungen).

### Must have
Kuratierte Variablenliste (5 bis 8 Variablen) mit verständlicher Kurzdefinition und Einheit
Regionsauswahl (vordefiniert oder Bounding Box)
Zeitreihe für Variable und Region aus Giovanni/AppEEARS-Daten, mindestens 15 bis 20 Jahre, monatlich
Zeitreihen-Plot
Linearer Trend mit Änderungsrate (Einheit pro Jahr/Dekade)
Signifikanztest (Mann-Kendall und/oder t-Test auf die Steigung) mit p-Wert und klarer Aussage “signifikant ja/nein”
Ergebnistext, der die vier Kernfragen beantwortet: was, wo, wie viel, signifikant?

## Should have
2 bis 3 fertige Demo-Szenarien, die per Klick laufen (z. B. Arktis, Amazonas, Sahel-Niederschlag)
Saisonalität entfernen (Anomalien oder STL)
Konfidenzintervall der Steigung im Plot
Geführter “Detective-Modus”: 3 bis 4 Fragen, die zur passenden Variable leiten
Zwei Regionen mit gegenläufigem Trend direkt vergleichen (steht explizit im Challenge-Text)
Hinweis, wenn die Zeitreihe zu kurz für Signifikanz ist (“mit mehr Jahren könnte der Trend signifikant werden”, ebenfalls aus dem Challenge-Text)
Validierung eines Ergebnisses gegen KNMI Climate Explorer oder NOAA-Stationsdaten

## Could have
Räumliche Trendkarte (Trend pro Gitterzelle)
earthaccess-Anbindung für automatischen Datenabruf statt manuellem Download
CSV/PNG-Export
Freitext-Suche oder KI-Empfehlung (“Dürre in Spanien” → passende Variablen und Region)
Nichtlineare Trends (LOWESS)
Docker-Image für Reproduzierbarkeit

## Won’t have (diesmal)
Eigene Datenbank (PostgreSQL/TimescaleDB), Grafana
Forecasting (ARIMA o. Ä.)
Echtzeit- oder Stundendaten
Java-Backend