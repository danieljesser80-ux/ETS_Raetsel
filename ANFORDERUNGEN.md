# Übersicht und Rückverfolgbarkeit – Weihnachtsfeierspiel

## 0. Sitzungseinstieg und aktueller Arbeitsstand

**Stand 30.11.2026 – lokaler Ordnerarbeitsbereich ohne Git.** Einstieg: Abschnitt 0 und 2, DOC-009; anschließend betroffene IDs. Historische Nachweise weiter unten bleiben erhalten und sind keine neuen Aufträge.

| Thema | Aktueller Stand |
|---|---|
| Projekt | GitHub Pages: https://danieljesser80-ux.github.io/ETS_Raetsel/; Repository danieljesser80-ux/ETS_Raetsel; Supabase als Backend. Die aktuelle Arbeitsumgebung ist ein lokaler Ordner ohne Git. |
| Arbeitsablauf | Änderungen lokal dokumentieren und implementieren. Tests werden nur auf ausdrücklichen Wunsch ausgeführt; der GitHub-Testworkflow ist ausschließlich manuell startbar. Der Kunde veröffentlicht selbst. Konsistenz- und Geheimnisprüfung bleiben verbindlich. Supabase-Änderungen vorher ausdrücklich benennen; SQL führt der Kunde aus. Kein ungefragter Reset oder Live-Spielstart. |
| Umsetzung | OFF-064 PR #2, OFF-069-Rücknahme PR #10 und OFF-070 PR #11 sind in `main`; OFF-065 PR #4, OFF-066/067 PR #5 und OFF-068 PR #6 ebenfalls. OFF-071, OFF-074 bis OFF-086 sind lokal implementiert. Kunde bestätigt am 20.11.2026, dass die Staffelübernahme funktioniert; Prüfstand und genaue Prüfschritte wurden nicht genannt. OFF-073: CSS-Regel auf GitHub Pages gesehen und Funktion vom Kunden bestätigt; keine SQL-Änderung. |
| Tests und Abnahme | OFF-086, Lauf 017: 68 gezielte UI-Tests bestanden. OFF-085 Lauf 016, OFF-083 Lauf 015, OFF-076 Lauf 014 und OFF-075 Lauf 013 bleiben dokumentiert. Geheimnisprüfung meldet vorhandene Treffer in DOC-002, Zeile 116. Keine vollständige Testsuite oder Baseline erstellt; Kundenprüfungen TST-K-022 bis TST-K-028 sowie Gesamtfreigabe offen. |
| Supabase | `supabase\schema.sql` enthält lokale OFF-072-, OFF-074-, OFF-075- und OFF-084-Änderungen. OFF-084 ergänzt `live_ranking` in `get_state`; diese SQL-Änderung muss gemeinsam mit dem aktuellen Webclient veröffentlicht werden. OFF-075 übernimmt die Punktestaffeln einmalig in `vorbereitet`/`anmeldung`; in späteren Phasen wird die noch ausstehende Übernahme mit Fehler abgelehnt. Der Kunde bestätigt OFF-075, aber nicht ausdrücklich den Prüfstand oder die Live-SQL-Ausführung. Frühere Live-Konfiguration nicht erneut geprüft. |
| Aufgaben | Import OFF-062/063 vom Kunden erfolgreich geprüft; Lauf 010 erkannte acht Aufgaben mit fünf Warnungen. Am 20.11.2026 angehängte Datei lokal mit dem Parser geprüft: 17 Aufgaben, keine Fehler oder Warnungen; sieben reine Auswahlaufgaben benötigen OFF-072 in veröffentlichtem Webclient und Live-Schema. Servervorschau, Übernahme, inhaltliche Prüfung und finale Aufgabenbestätigung offen. Lösungen nicht im Projekt ablegen. |
| Offene Arbeiten | OFF-084–086 sind lokal umgesetzt; `supabase\schema.sql` und aktueller Webclient müssen gemeinsam veröffentlicht werden, danach TST-S-079B/TST-S-080/TST-S-081 prüfen. OFF-079–083 bleiben lokal umgesetzt und benötigen Veröffentlichung/Kundenprüfung; Läufe 015–017 dokumentieren die Nachweise. OFF-075: Funktion vom Kunden bestätigt; vollständiger Umfang von TST-K-022 sowie Prüfstand und Live-SQL-Ausführung nicht bestätigt. Die vorhandenen Treffer der Geheimnisprüfung in DOC-002 müssen getrennt geklärt werden. OFF-073: Kunde bestätigt am 20.11.2026, dass es funktioniert; geprüfte Geräte nicht genannt, vollständiger Smartphone-/Desktop-Nachweis TST-K-021 offen. TST-K-020 und visuelle Prüfung OFF-064/069/070/071 bleiben offen. Weiter offen: reale Generalprobe mit zwei Gruppen, Aufgabenbestätigung, Lastmessung bis 100 Teilnehmer/25 Gruppen, Geräteprüfung, finale Baseline und Gesamtfreigabe. |
| Performance | OFF-058–061 implementiert; reale Mehrverbindungs-/Lastmessung, EXPLAIN, Nutzlast- und Browservergleich nicht nachgewiesen. |
| Baseline | BL-001 Anforderungsbaseline freigegeben; BL-008 historisch eingefroren, nicht freigegeben. Neue Einsatzbaseline erst nach Generalprobe und Kundenfreigabe. |
| Geheimnisse | Lösungen, Admincodes und private Schlüssel nicht ins Repository; keine Live-Daten in Testnachweisen. |

**OFF-069 (16.11.2026):** PR #9 wurde vom Kunden abgelehnt; die Rücknahme auf das abgenommene Design aus PR #6 und die Entfernung der zwei neuen Assets erfolgten in [PR #10](https://github.com/danieljesser80-ux/ETS_Raetsel/pull/10), gemergt in `main` am 16.11.2026. Visuelle Kundenprüfung der veröffentlichten Seite bleibt offen. Keine SQL-Änderung.

**OFF-070 (17.11.2026):** In [PR #11](https://github.com/danieljesser80-ux/ETS_Raetsel/pull/11), gemergt am 17.11.2026, wurden „erledigt“-Beschriftungen entfernt, nicht abschließende Fehlerrückmeldungen erhalten und terminale Rückmeldungen auf 3 Sekunden gesetzt. Keine Supabase-/Schemaänderung; visuelle Kundenabnahme nach Veröffentlichung offen.

**OFF-071 (19.11.2026):** Smartphone-Spieleransicht lokal behutsam optimiert; Regeln-Link, Phasenlink, Gruppenbeschriftung und vereinbarte Anzeigeentfernungen umgesetzt. Keine Änderung an Spielregeln, Daten, Supabase oder anderen Ansichten. Schnelltests bestanden; manuelle Smartphone-/Kundenprüfung und Veröffentlichung offen.

**OFF-064 (Klärung 19.11.2026):** Zwei Punkte (Zählerbeschriftung „erledigt“, einsekündige Rückmeldung) sind durch OFF-070 ersetzt; fünf übrige Punkte bleiben mit offener Verifikation.

**OFF-070 (Klärung 19.11.2026):** Eine Fehlermeldung bei verbleibenden Versuchen bleibt auch beim Tippen sichtbar und wird erst durch die nächste Abgabe ersetzt. PR-/CI-/Abnahmestand nicht neu geprüft.

**OFF-071 (historische Klärung vor Freigabe am 19.11.2026):** Mobile Spieleransicht und Screenshots analysiert; Änderungen auf Smartphones begrenzt, Gruppenwortzeit dort in allen Phasen ausblenden, endgültigen Platz nach Spielende beibehalten.

**OFF-072 (19.11.2026):** Reine Auswahlaufgabe ergänzt und lokal verifiziert. Schnelltests 352/352, gezielte PGlite-Regression 20/20; keine Veröffentlichung, Live-SQL-Ausführung, Kundenabnahme oder neue Baseline. Details in DOC-006 und DOC-007; offene Anträge und Nachweis in DOC-008.

**OFF-074 (20.11.2026):** KAN-081, SWA-081, ARC-016, UNA-052 und TST-U-040/TST-S-078/TST-K-022 abgeleitet. Neue Punktestaffeln verwenden die Kundenvorlagen; neunwertige Altstaffeln bleiben mit unveränderter Rangbedeutung gültig. Das Schema setzt nur den Spalten-Default, vorhandene Werte bleiben erhalten. Lauf 012: Schnelltests 368/368, PGlite 20/20 und Konsistenzprüfung 457 IDs sauber. Keine Live-SQL-Ausführung, Veröffentlichung, Kundenprüfung oder Baseline.

**OFF-075 (20.11.2026):** Nach „umsetzen“ lokal implementiert und geprüft (Lauf 013). Das SQL übernimmt die Staffeln einmalig nur vor Gruppeneinteilung; spätere Anpassungen bleiben erhalten. Der Kunde bestätigt „funktioniert“; Prüfstand und vollständiger Umfang von TST-K-022 bleiben unbestätigt.

**OFF-076 (20.11.2026):** Smartphone-Spieleransicht nach freigegebener Vorschau lokal umgesetzt und geprüft (Lauf 014). Nächster Schritt, beschrifteter Fortschritt, kompakte Rätselzustände und sekundäre Aufgeben-Aktion sind vorhanden; Spielregeln, API und Daten bleiben unverändert. Veröffentlichung und Smartphone-Kundenprüfung offen.

**OFF-078 (20.11.2026):** Alter Bild-Stil mit wesentlich größerem Gruppennamen und der Beschriftung „DEINE GRUPPE:“ darüber lokal wiederhergestellt; der Spielerlink zur Bestenliste wurde vollständig entfernt. Veröffentlichung und Kundenprüfung offen.

**OFF-079 (22.11.2026):** Rollenabhängige Rangdarstellung umgesetzt: Aufgabenstatus ohne laufenden Platzhinweis; der Spielleiterkopf zeigt nur „Platz <n> von <m> Gruppen“ und „Rätsel fertig“. Nicht-Spielleiter sehen die angepasste Rangliste direkt auf dem Handy. Veröffentlichung und Kundenprüfung offen.

**OFF-080 (22.11.2026):** Veralteter Frontend-Check korrigiert: Vorbereitung akzeptiert eindeutige A–Z-Wörter beliebiger Länge und meldet keine Wortlängen-/Gruppenstärkenbeziehung mehr. Veröffentlichung und Kundenprüfung offen.

**OFF-081 (22.11.2026):** Admin-Link und verbesserte Schnellstart-Anleitung lokal umgesetzt. Die Anleitung beginnt mit fünf Spieler-Schritten und einer sechsteiligen Admin-Checkliste; bestehende Detailregeln bleiben darunter. Veröffentlichung und Kundenprüfung offen.

**OFF-082 (22.11.2026):** Vom Kunden übernommener Vorschlag für die Monitor-Präsentation: vier große textarme Ablaufstationen, QR separat rechts und Punktestaffel mit einzelnen Rangspalten 1–11+ sowie farbigen Zeilen Leicht/Mittel/Schwer. Prominent zeigen: nur Spielleiter öffnet/sendet, Zeit startet beim Öffnen, exakt bis drei Versuche beziehungsweise eine Abgabe, schnell und richtig gibt mehr Punkte, Platz und Punkte bleiben bis Spielende vorläufig. Umsetzung wartet auf „umsetzen“.

**OFF-083 (30.11.2026):** Erfolgreiches Gruppenrätsel zeigt jetzt lokal dieselbe kompakte Meldung `✓ Richtig` wie Folgeaufgaben; `Wort gelöst! Vorläufig Platz …` wurde entfernt. Veröffentlichung und Kundenprüfung offen.

**OFF-084 (30.11.2026):** Spielerstatus und Rangliste sind im selben `get_state`-Abruf gebündelt; separater `beamer_state`-Pollingabruf entfällt. Fehlende Rangdaten werden sichtbar gemeldet. Technische Web-/Architekturverträge wurden auf aktuellen Stand korrigiert. Webclient und SQL gemeinsam veröffentlichen.

**OFF-085 (30.11.2026):** Reconnect wird nach erfolgreichem Abruf eindeutig aufgelöst, Phasenfehler sind handlungsbezogen, Punktestaffelfehler nennt 9/11 Werte, fehlendes Cron wird stark gewarnt und gekoppelte SQL-/Webveröffentlichung ist vorgeschrieben. Lauf 016: 139 gezielte Webtests bestanden.

**OFF-086 (30.11.2026):** Spielleiter tragen nach Wortabschluss dauerhaft „DU BIST SPIELLEITER“; Restzeit wird ab fünf Minuten und ab einer Minute visuell dringlich, und „Gruppen einteilen“ bleibt bei fehlendem Cron deaktiviert. Lauf 017: 68 gezielte UI-Tests bestanden.

**Pflege:** Tatsächliche Änderungen, Tests, Veröffentlichung und Abnahme getrennt dokumentieren. Historische Angaben nicht als aktuellen Stand ausgeben.

## 1. Dokumentstand und Vorgehen

| Merkmal | Stand |
|---|---|
| Dokument-ID | DOC-001 |
| Version | 0.98 |
| Datum | 20.11.2026 |
| Status | Baseline für ersten Release freigegeben (AEN-006) |
| Zweck | Gemeinsame Grundlage für Anforderungen, Änderungen, Architektur, Implementierung und Prüfung |
| Einsatz | Private Weihnachtsfeier, maximal 100 Spieler |

Dieses Dokument ist der Einstieg in die maßgebliche, nach Ebenen getrennte Dokumentation. Die freigegebene Dokumentstruktur ersetzt keine fachliche Freigabe. Bestehende Dateien im Arbeitsordner sind durch dieses Dokument weder bewertet noch als Umsetzung anerkannt.

**Statusbegriffe:** „Bestätigt“ bezeichnet eine ausdrücklich genannte Kundenvorgabe. „Abgeleitet“ bezeichnet eine technische Anforderung zur Erfüllung dieser Vorgaben; sie ist noch nicht separat freigegeben. „Vorschlag“ bezeichnet eine mögliche Lösung. „Offen“ erfordert eine Entscheidung. „Freigegeben“ wird erst nach ausdrücklicher Zustimmung verwendet.

### 1.1 Kennzeichnung und Rückverfolgbarkeit

| Präfix | Ebene |
|---|---|
| KAN | Kundenanforderung: Was benötigt der Veranstalter beziehungsweise Spieler? |
| SWA | Softwareanforderung: Welches überprüfbare Verhalten muss die Software liefern? |
| ARC | Architekturentscheidung oder Architekturbaustein |
| UNA | Unit-/Komponentenanforderung: Vertrag eines abgegrenzten Softwarebausteins |
| TST-K | Kundenabnahme-/End-to-End-Test |
| TST-S | Software-/Systemtest |
| TST-A | Architektur-/Integrationstest |
| TST-U | Unit-/Komponententest |
| ENT | Offene Entscheidung |
| AEN | Änderungsantrag nach der initialen Sammlung |
| OFF | Änderungsantrag des Kunden mit Status (DOC-008) |
| BL | Baseline: eingefrorener, nachprüfbarer Gesamtstand (DOC-009) |

„Unit“ meint hier eine Softwarekomponente mit klarer Verantwortung und Schnittstelle, nicht ausschließlich einen einzelnen Funktionsaufruf.

IDs bleiben dauerhaft stabil und werden nicht neu vergeben. Entfallene Anforderungen bleiben als „entfallen“ mit Begründung erhalten. Änderungen nennen die betroffenen IDs. Die Kette lautet: **KAN → SWA → ARC/UNA → TST**. Architektur und Komponenten dürfen mehrere Anforderungen erfüllen.

### 1.2 Entwicklungsablauf

1. Initiale Kundenanforderungen prüfen, offene Entscheidungen klären und Baseline ausdrücklich freigeben.
2. Änderungen als AEN erfassen, Auswirkungen analysieren und vor Umsetzung entscheiden.
3. Softwareanforderungen mit messbaren Akzeptanzkriterien aus Kundenanforderungen ableiten.
4. Architektur und Komponentenverträge festlegen und mit Anforderungen verknüpfen.
5. Implementieren und Tests auf allen Ebenen ausführen.
6. Ergebnisse und verbleibende Abweichungen dokumentieren; Kundenabnahme und Release ausdrücklich freigeben.

Keine Anforderung gilt allein durch ihre Dokumentation als implementiert oder bestanden. Zum Abschluss müssen auch zusätzliche, nicht rückverfolgbare Funktionen auf unbeabsichtigte Erweiterung des Umfangs geprüft werden.

### 1.3 Freigegebene kostenbewusste KI-Arbeitsstrategie

Gemäß AEN-002, OFF-057/AEN-056 und AEN-057 gilt folgende Arbeitsstrategie. Sie ist eine organisatorische Vorgabe, keine Freigabe der Spielregeln und keine bereits aktivierte Modellkonfiguration. Kostenoptimierung berücksichtigt die tatsächliche Tarifabrechnung und Nacharbeit; kleinere Modelle oder weniger Tokens garantieren keine bestimmte Geldersparnis.

| Tätigkeit | Modell | Einsatzregel |
|---|---|---|
| Kunden- und Softwareanforderungen | Sonnet 5.5 | Regeln präzisieren und überprüfbare Kriterien ableiten |
| Architektur | Sonnet 5.5; gezielt Opus 5.5 | Opus nur für klar abgegrenzte schwierige Fragen zu Parallelität, Berechtigungen oder Transaktionen, die den zusätzlichen Aufwand rechtfertigen; keine pauschale zweite Begutachtung |
| Komponentenverträge und Implementierung | Sonnet 5.5 | Zusammenhängende, begrenzte Arbeitspakete |
| Unabhängige Testentwicklung | Sonnet 5.5 | Erwartetes Verhalten aus freigegebenen Anforderungen und Schnittstellen ableiten |
| Einfache Dokumentpflege und delegierte Testausführung | Gemini 3.8 Flash | Nur eindeutige, begrenzte Aufgaben; keinen zusätzlichen Agenten allein für ein günstigeres Modell starten, gewöhnliche Testbefehle direkt ausführen |

**Modellersatz (AEN-057, 09.11.2026):** Kunde verlangt „ersetze Haiku mit Gemini Flash“. Gemeint ist Gemini 3.8 Flash aus der gezeigten Modellauswahl; es ersetzt Haiku 5.5 ausschließlich in der aktiven Strategie für einfache Aufgaben. Historische AEN-/OFF-Einträge bleiben als damalige Entscheidungen erhalten. In der vorgelegten Preistabelle fehlen Preise für Gemini 3.8 Flash; daraus keine belegte Kostenersparnis ableiten. Sichtbare Hauptmodellverfügbarkeit ist keine Garantie der Agentenverfügbarkeit; bei Delegation weiterhin explizit auswählen und fehlende Verfügbarkeit offenlegen. Keine automatische Umschaltung des Hauptmodells.

**Kontextauswahl:** Zum Einstieg DOC-001 nur Abschnitt 0 und 2 sowie DOC-009 lesen; Abschnitt 1.3 bei Fragen zu Arbeitsweise/Modellwahl. Anschließend betroffene OFF/KAN/SWA/ARC/UNA/TST anhand ihrer IDs suchen und nur maßgebliche Definitionen, notwendige Querverweise, relevante Codeabschnitte und Nachweise lesen. Ganze OFF-/AEN-Historien, Archive oder vollständige Sitzungsverläufe nicht vorsorglich laden. Definitionen nicht so kürzen, dass Bedingungen oder Ausnahmen verloren gehen. Bereits gelesenen unveränderten Kontext innerhalb einer Sitzung nicht erneut vollständig laden.

**Delegation:** Normalen Kontext statt langen Kontext verwenden. Kleine Aufgaben direkt erledigen; Agenten nur für konkrete größere Pakete einsetzen, deren unabhängige Bearbeitung den zusätzlichen Kontext und Aufruf rechtfertigt. Agenten erhalten nur relevante Dokumentauszüge, IDs, Schnittstellen und ein eindeutiges Abschlusskriterium. Keine dauerhaft laufenden Agenten, doppelten Erkundungen oder mehrfachen Reviews ohne konkrete neue Fragestellung.

Für geeignete Implementierungspakete sind zwei getrennte Agentenkontexte vorgesehen: Implementierung und unabhängige Testentwicklung. Der Testagent erhält zunächst keine Implementierung, sondern Anforderungen, Komponentenverträge und nötige Testwerkzeugkonfiguration. Er schreibt nicht in Implementierungsdateien; der Implementierungsagent verändert nicht die unabhängig erstellten Tests. Parallele Arbeit nutzt getrennte Dateibereiche. Danach werden Tests gegen die Umsetzung ausgeführt; Abweichungen werden anhand der Anforderungen geklärt, nicht durch bloßes Anpassen der Erwartungen an den Code.

Agenten werden erst gestartet, wenn ein konkretes Arbeitspaket mit ausreichend geklärten Regeln und Schnittstellen vorliegt. Modellwahl für gestartete Agenten wird explizit gemäß dieser Strategie gesetzt, soweit verfügbar. Nicht verfügbare Modelle werden offengelegt; es wird kein stiller Ersatz als identische Konfiguration dargestellt. Das Modell dieser Hauptsitzung bleibt von der App-Auswahl abhängig.

**Bündelung:** Änderungswünsche weiterhin bis „umsetzen“ sammeln; alle geklärten offenen Anträge gemeinsam bearbeiten. Zusammengehörige Änderungen je Stufe kohärent bündeln, relevante gemeinsame Definitionen nur einmal prüfen und doppelte Ableitungen vermeiden. Keine zusätzlichen Freigaben zwischen den drei Stufen. Dokumentenkette, Prüfungen nach jeder Änderung, unabhängige Tests bei geeigneten größeren Paketen und Kundenhoheit bleiben erhalten.

**Technischer Konfigurationsstand (09.11.2026):** Die [offizielle App-Konfigurationsreferenz](https://docs.github.com/en/copilot/reference/github-copilot-app-reference/repository-configuration) ist geprüft. Sie dokumentiert keine Schlüssel für Haupt- oder Agentenmodelle. Daher keine erfundene Modellkonfiguration in `.github\github-app.yml` und keine neue Konfigurationsdatei allein für diese Maßnahmen. Die Regeln werden über die bestehende Projektinstruktionsdatei eingebunden; Hauptmodellwahl durch den Kunden in der App, explizite Agentenmodellwahl bei tatsächlicher Delegation. Das Hauptmodell wurde durch AEN-056 nicht umgestellt; Tarifersparnis und Befolgung in künftigen Sitzungen sind nicht gemessen.

## 2. Dokumentverzeichnis

Jede ID hat genau eine maßgebliche Definitionsstelle. Querverweise und die Matrix ersetzen diese Definition nicht. Die sieben aktiven Dokumente der Anforderungskette werden bei Änderungen gemeinsam auf Konsistenz geprüft (AEN-022: SWA in DOC-002, UNA in DOC-004 aufgegangen; die Dokument-IDs DOC-003 und DOC-005 sind entfallen und werden nicht neu vergeben). DOC-010 ist die ergänzende technische Formatbeschreibung.

| Dokument-ID | Dokument | Maßgeblicher Inhalt | Version |
|---|---|---|---|
| DOC-001 | [Übersicht und Rückverfolgbarkeit](ANFORDERUNGEN.md) | Sitzungseinstieg/Arbeitsstand, Vorgehen, KI-Arbeitsstrategie, Statusbegriffe, Dokumentverzeichnis, Matrix und Freigabestand | 0.98 |
| DOC-002 | [Kunden- und Softwareanforderungen](docs/KUNDENANFORDERUNGEN.md) | KAN, ENT, Entscheidungen, Aufgabenideen und SWA | 0.36 |
| DOC-004 | [Architektur und Komponenten](docs/ARCHITEKTUR.md) | ARC, UNA, Daten-/Zustandsentwurf und Infrastrukturrahmen | 0.33 |
| DOC-006 | [Testkonzept und Testspezifikation](docs/TESTSPEZIFIKATION.md) | TST, Testkonzept und Nachweisregeln | 0.43 |
| DOC-007 | [Änderungsregister](docs/AENDERUNGSREGISTER.md) | AEN und Dokumenthistorie | 0.98 |
| DOC-008 | [Änderungsanträge](docs/AENDERUNGSANTRAEGE.md) | Änderungsanträge (OFF) mit Status und Statusverlauf; nie gelöscht | 0.78 |
| DOC-009 | [Konfigurationsmanagement](docs/KONFIGURATIONSMANAGEMENT.md) | Änderungskontrolle, Konfigurationselemente, Baselines (BL) | 1.3 (rekonstruiert) |
| DOC-010 | [Aufgabenformat](docs/AUFGABENFORMAT.md) | Ergänzende technische Formatbeschreibung für den Aufgabenimport | 0.3 |
Die [ursprüngliche Gesamtsammlung v0.1](docs/archiv/ANFORDERUNGEN-v0.1.md) ist ausschließlich ein historischer, unveränderter Stand und keine aktive Definitionsquelle.

## 3. Rückverfolgbarkeitsmatrix

Seit AEN-022 bildet die Matrix Kundenanforderungen auf Testnachweise ab. Kundenabnahme und technische Verifikation sind in DOC-006 getrennt gekennzeichnet. Die Ableitung SWA → ARC → UNA steht in den Quellspalten der Tabellen in DOC-002 und DOC-004.

| Kundenanforderungen | Testnachweis |
|---|---|
| KAN-001, KAN-003, KAN-004, KAN-005 | TST-K-001 |
| KAN-002 | TST-K-005 |
| KAN-006 bis KAN-010 | TST-K-002 |
| KAN-011, KAN-012 | TST-K-003 |
| KAN-013, KAN-014, KAN-018, KAN-020 | TST-K-004, TST-K-008 |
| KAN-016, KAN-017 | TST-K-007 |
| KAN-019 | abgelöst durch KAN-028 |
| KAN-015 | TST-K-006 |
| KAN-021, KAN-023, KAN-024 | TST-K-009 |
| KAN-022 | abgelöst durch KAN-056 |
| KAN-025, KAN-026 | TST-K-010 |
| KAN-027 | TST-K-011 |
| KAN-028 bis KAN-033 | TST-K-012 |
| KAN-034 | TST-K-013 |
| KAN-035 | TST-K-014 |
| KAN-036 bis KAN-047 | TST-K-015 |
| KAN-048 bis KAN-051 | TST-S-037 bis TST-S-042 |
| KAN-052 bis KAN-058 | TST-K-016 |
| KAN-059, KAN-060 | TST-K-017 |
| KAN-061 | TST-K-061 |
| KAN-062 | TST-K-062 |
| KAN-063 | TST-K-063 |
| KAN-070 bis KAN-072 | TST-K-019 |
| KAN-073 | TST-K-018 |
| KAN-074 bis KAN-079 | TST-U-038, TST-S-077, TST-K-020 |
| KAN-080 | TST-U-039, TST-K-021 |
| KAN-081 | TST-U-040, TST-S-078, TST-K-022 |
| KAN-082 | TST-U-041, TST-S-079, TST-K-023 |
| KAN-083 | TST-K-024 |
| KAN-084 | TST-K-025 |
| KAN-085 | TST-K-026 |
| KAN-086 | TST-K-027 |
| KAN-087 | TST-K-028 |
| KAN-088 | TST-U-042 |
| KAN-089 | TST-S-079B |
| KAN-090 | TST-U-043, TST-S-080 |
| KAN-091 | TST-U-044, TST-S-081 |

## 4. Freigabe- und Entwicklungsstand

| Ebene | Stand |
|---|---|
| Kundenanforderungen | ENT-008 bleibt offen; Anforderungsbaseline für ersten Release freigegeben (AEN-006), Folgeänderungen beauftragt, keine neue Release-Freigabe |
| Softwareanforderungen | DOC-002 enthält die rekonstruierten Basisanforderungen und Ergänzungen bis SWA-089; abgelöste Regeln sind gekennzeichnet. |
| Architektur | GitHub Pages + Supabase vom Kunden gewählt (ENT-011); Details Entwurf |
| Komponentenanforderungen | Abgeleiteter Entwurf, ergänzt bis UNA-060; Details und Status siehe DOC-004. |
| Implementierung | OFF-064/069/070 sind laut PR #2/#10/#11 in `main`. OFF-071, OFF-074 bis OFF-084 lokal umgesetzt; Veröffentlichung steht aus. |
| Tests | OFF-076 Lauf 014: 371 schnelle Tests und 65 gezielte View-/Renderer-Tests bestanden; Konsistenzprüfung sauber. Geheimnisprüfung meldet bestehende Treffer in DOC-002. Vollständige Testsuite nicht ausgeführt. Smartphone-/Beamer- und Kundenprüfung bleiben offen. |
| Baseline / Kundenabnahme / Release | Konfigurationsmanagement nach DOC-009 (AEN-014). BL-001: Anforderungsbaseline „v0.5“ für den ersten Release vom Kunden freigegeben am 05.11.2026 (AEN-006). BL-002: Gesamtstand eingefroren, Freigabe offen. BL-003 bis BL-007 abgelöst. BL-008: Stand nach AEN-021 eingefroren, Freigabe offen; die nächste Baseline folgt vor der Generalprobe (AEN-022). Kundenabnahme und Release nicht erfolgt. |

### Historische Änderungsnachweise

Der kompakte aktuelle Kunden-/Arbeitsstand und die offenen Anschlussarbeiten stehen maßgeblich in Abschnitt 0. Die folgenden Änderungsbeschreibungen sind historische Nachweise; sie sind keine zusätzlichen aktuellen Aufträge und keine Aufforderung, bereits bestätigte Veröffentlichungen erneut durchzuführen.

**Aktueller Änderungsstand (06.11.2026):** OFF-022 (AEN-024) ist lokal verifiziert, Nachweis [Lauf 002](testprotokolle/lauf-002.md). OFF-023 bis OFF-029 sind mit AEN-028 in drei Stufen umgesetzt und lokal verifiziert, Nachweis [Lauf 003](testprotokolle/lauf-003.md). Vor Veröffentlichung das aktualisierte `supabase\schema.sql` ausführen; bestehende abgeschlossene Antworten bleiben auch nach der Migration abgeschlossen. Keine neue Baseline oder Veröffentlichung.

OFF-030 (Sammlung AEN-029) ist mit AEN-030 in drei Stufen umgesetzt und lokal verifiziert: grafischer Ablauf in der Anleitung mit wiederholter freier Rätselwahl, manuellem Ende durch den Admin nach 45 Minuten und begleitendem Monitor-Ranglistenhinweis. Nachweis [Lauf 004](testprotokolle/lauf-004.md); reine Anleitungsänderung, keine automatische Abschaltung.

Die lokale Prüfung vor Veröffentlichung wurde mit AEN-031 erfolgreich ausgeführt, Nachweis [Lauf 005](testprotokolle/lauf-005.md). Keine Produktionscodeänderung, keine neue Baseline, Kunden-/Release-Freigabe und Veröffentlichung unverändert offen.

OFF-031 (Sammlung AEN-032) ist mit AEN-034 umgesetzt und lokal verifiziert: separate kurze Präsentation unter `web\praesentation.html`, nur Grundprinzipien, keine einzelnen Rätsel.

OFF-032 (Sammlung AEN-033) ist mit OFF-031 in drei Stufen umgesetzt und lokal verifiziert: bestehende Anleitung kompakter und allgemeiner, ohne einzelne Rätsel. Hauptinhalt von 980 auf 364 Wörter reduziert; Präsentation 57 Wörter. Nachweis [Lauf 006](testprotokolle/lauf-006.md); keine Spielregel-/Backendänderung, Veröffentlichung durch den Kunden offen.

OFF-033 bis OFF-035 sind mit AEN-036 in drei Stufen umgesetzt und lokal verifiziert ([Lauf 007](testprotokolle/lauf-007.md)). Desktop-Admin mit erhaltenen Tabpanels/internem Scrollen; einseitige Monitor-Anleitung mit kompakter Grafik; Präsentation mit gemeinsamem QR-Renderer zur Spielseite derselben Website. Lokale Datei-/Loopbackvorschauen zeigen einen Veröffentlichungshinweis statt eines unbrauchbaren Smartphone-QR. Spieler/Spielregeln/Backend unverändert; Sammlung AEN-035 bleibt erhalten.

### 4.1 Historische Konsistenzstatus

**Fehlerkorrektur AEN-054:** „DELETE requires a WHERE clause“ beim Reset durch explizite WHERE-Bedingungen der Token-Löschung in Reset und Admincode-Wechsel behoben. Bestehende KAN/SWA unverändert; UNA-031 und TST-S-036/TST-U-028 präzisiert. 329 schnelle/530 volle Tests lokal bestanden, Konsistenz/Geheimnisse sauber. Kunde bestätigt erneutes SQL-Update und erfolgreichen Reset mit bearbeitbaren Vorbereitungsfeldern. Admincode-Wechsel nur lokal geprüft.

**Aktueller Stand AEN-053 (08.11.2026):** Drei Stufen abgeschlossen: KAN-036 bis KAN-047 → SWA-041 bis SWA-050 → UNA-027 bis UNA-032 → TST und Umsetzung. OFF-037 bis OFF-055 lokal verifiziert; OFF-056 vorbereitet und lokal simuliert, reale Durchführung beim Kunden offen. Nachweis [Lauf 009](testprotokolle/lauf-009.md). Keine neue Baseline, Veröffentlichung oder Kundenabnahme. Nachfolgende Wartehinweise sind historische Sammlung, nicht erneut ausstehende Umsetzung.

OFF-052 bis OFF-056 (AEN-052) sind als vom Kunden übernommene Vorschläge gesammelt/geklärt: Vorbereitungsstatus, Spieler-Verbindungsanzeige, Restzeit-Warnungen, CSV-Ergebnisexport und Generalprobe mit zwei Gruppen. Keine Anwendungsänderung; reale Geräte-/Supabaseabnahme bleibt separat nachzuweisen. Alle offenen Anträge OFF-037 bis OFF-056 gemeinsam auf „umsetzen“.

OFF-051 (AEN-051) ist gesammelt/geklärt: Beamer-Ansicht als eigene Seite in neuem Tab/Fenster, Admin bleibt geöffnet, Beamer-beenden-Button entfällt. Laufende Aktualisierung und Countdown erhalten; bisherige integrierte Rückkehrvorgabe ersetzt. Noch keine Anwendungsänderung. Alle offenen Anträge OFF-037 bis OFF-051 gemeinsam auf „umsetzen“.

OFF-050 (AEN-050) ist gesammelt/geklärt: eigene Gruppenzeit je Aufgabe, live im Rätsel und in Übersicht, nach Abschluss feste Dauer; Gruppenwort ab Einteilung ausdrücklich eingeschlossen. Gesamtspielzeit separat, bestehende Mess-/Wertungsregeln erhalten. Noch keine Anwendungsänderung. Alle offenen Anträge OFF-037 bis OFF-050 gemeinsam auf „umsetzen“.

OFF-049 (AEN-049) ist gesammelt/geklärt: Anmeldecountdown im Admin nur bei offener Anmeldung, danach ausblenden; ab Gruppeneinteilung allein Spielcountdown gemäß OFF-048. Lokale Ursache geprüft, noch keine Codeänderung. Alle offenen Anträge OFF-037 bis OFF-049 gemeinsam auf „umsetzen“.

OFF-048 (AEN-048) ist gesammelt/geklärt: Spielcountdown ab Gruppeneinteilung, Dauer in Vorbereitung konfigurierbar, Startwert 25 Minuten, Anzeige Spieler/Admin/Beamer und automatisches serverseitiges Ende. Ersetzt bei Umsetzung die bisherige 45-Minuten-/Nur-manuell-Regel; noch keine Anwendungsänderung. Alle offenen Anträge OFF-037 bis OFF-048 gemeinsam auf „umsetzen“.

OFF-047 (AEN-047) ist gesammelt/geklärt: neuer zentraler Admin-Reiter Vorbereitung für Gruppengröße, Wortliste, Aufgaben/Lösungen/Schwierigkeiten und Punktestaffeln; ersetzt die zuvor vorgesehenen Konfigurationsorte aus OFF-042/044/046. Steuerung bleibt für Start/Ende/laufende Bedienung; Phasen und Monitorvorgaben bleiben. Noch keine Anwendungsänderung. Alle offenen Anträge OFF-037 bis OFF-047 gemeinsam auf „umsetzen“.

OFF-046 (AEN-046) ist gesammelt/geklärt: Gruppenwortliste im Admin-Reiter Aufgaben, nur vor Gruppeneinteilung bearbeitbar; bestätigter Default-Vorschlag extern gespeichert. Noch keine Anwendungsänderung. Alle offenen Anträge OFF-037 bis OFF-046 gemeinsam auf „umsetzen“.

OFF-045 (AEN-045) ist gesammelt/geklärt: Gruppenwörter der ersten Aufgabe ungefähr gleich lang und gleich schwer auswählen, ohne feste oder automatische Regel. Noch keine Inhalts-/Codeänderung. Alle offenen Anträge OFF-037 bis OFF-045 gemeinsam auf „umsetzen“.

OFF-037 bis OFF-039 (AEN-039) sind gesammelt und geklärt: Fehlversuch 1/2 bleibt im Rätsel, nach dem dritten zurück; Anleitungslink nur in geöffneten Rätseln ausblenden; Aufgeben nach Bestätigung endgültig mit 0 Punkten. Noch keine Code-/Schemaänderung; gemeinsame Umsetzung auf „umsetzen“.

OFF-036 ist mit AEN-038 in drei Stufen umgesetzt und lokal verifiziert ([Lauf 008](testprotokolle/lauf-008.md)). Spielerübersicht kompakter, Gruppenname größer; nach Wortlösung weder Buchstaben noch Wortaufgabenbereich, Teilnehmerliste bleibt. Spielregeln/Backend unverändert. Sammlung AEN-037 bleibt erhalten; Veröffentlichung durch Kunden offen.

Diese Querverweise sind keine neuen Definitionen. Die Prüfung vergleicht sie mit den maßgeblichen Statusspalten.

| Referenz | Status |
|---|---|
| ENT-008 | offen |
| OFF-022 | verifiziert |
| OFF-023 | verifiziert |
| OFF-024 | verifiziert |
| OFF-025 | verifiziert |
| OFF-026 | verifiziert |
| OFF-027 | verifiziert |
| OFF-028 | verifiziert |
| OFF-029 | verifiziert |
| OFF-030 | verifiziert |
| OFF-031 | verifiziert |
| OFF-032 | verifiziert |
| OFF-033 | verifiziert |
| OFF-034 | verifiziert |
| OFF-035 | verifiziert |
| OFF-036 | verifiziert |
| OFF-037 | verifiziert |
| OFF-038 | verifiziert |
| OFF-039 | verifiziert |
| OFF-040 | verifiziert |
| OFF-041 | verifiziert |
| OFF-042 | verifiziert |
| OFF-043 | verifiziert |
| OFF-044 | verifiziert |
| OFF-045 | verifiziert |
| OFF-046 | verifiziert |
| OFF-047 | verifiziert |
| OFF-048 | verifiziert |
| OFF-049 | verifiziert |
| OFF-050 | verifiziert |
| OFF-051 | verifiziert |
| OFF-052 | verifiziert |
| OFF-053 | verifiziert |
| OFF-054 | verifiziert |
| OFF-055 | verifiziert |
| OFF-056 | umgesetzt |

OFF-040 (AEN-040) ist zusätzlich gesammelt/geklärt: Punktevergabe mit Platz-/Punktestaffel, Fehlversuchen/Abschluss, Gesamtpunkten und vorläufiger/finaler Wertung in der einseitigen Anleitung erläutern. Keine Änderung der Spielregeln oder Präsentation; gemeinsame Umsetzung OFF-037 bis OFF-040 auf „umsetzen“.

## 5. Arbeitsumgebung und Voraussetzungen (AEN-007)

OFF-044 (AEN-044) ist gesammelt/geklärt: drei vollständige Schwierigkeitspunktestaffeln im Admin-Steuerungsbereich, bestätigte Startwerte, Änderungen nur vor Gruppeneinteilung; Gruppenwort ebenfalls einstufbar, zunächst mittel. Erweitert OFF-040/OFF-042, keine Implementierung bisher. Alle offenen Anträge OFF-037 bis OFF-044 gemeinsam auf „umsetzen“.

OFF-043 (AEN-043) erweitert das geplante Aufgeben auf das Starträtsel: bestätigender Spieler wird Spielleiter, Gruppenwort endgültig 0 Punkte, Folgerätsel freigeschaltet. Noch keine Code-/Schemaänderung. Gemeinsame Umsetzung aller offenen Anträge OFF-037 bis OFF-043 auf „umsetzen“.

OFF-042 (AEN-042) ist gesammelt/geklärt: zusätzliche Schwierigkeitsstufe leicht/mittel/schwer je Aufgabe im Admin konfigurierbar, bisherige Kategorien bleiben; vorhandene Aufgaben zunächst mittel, Wertung unverändert. Noch keine Code-/Schemaänderung; gemeinsame Umsetzung OFF-037 bis OFF-042 auf „umsetzen“.

OFF-041 (AEN-041) ist gesammelt/geklärt: Geocaching in der Spielerübersicht dauerhaft neutral nummerieren, tatsächlichen Ort erst nach Öffnen/Zeitstart anzeigen; Adminbezeichnungen erhalten. Noch keine Code-/Schemaänderung. Alle offenen Anträge OFF-037 bis OFF-041 gemeinsam auf „umsetzen“.

| Punkt | Festlegung / Stand |
|---|---|
| Betrieb | Einmaliger Einsatz an einem Nachmittag; danach Projekt und Daten löschen (ENT-012). |
| Supabase | Ein einziges Projekt (Free) für Entwicklung, Test und Feier. Kein zweites Testprojekt. Daten werden vor der Feier zurückgesetzt (Tabellen leeren, Wortliste laden). Docker ist nicht vorhanden und nicht vorgesehen. |
| Hosting | GitHub-Repository mit GitHub Pages, Konto beim Kunden: `danieljesser80-ux/ETS_Raetsel` (privates Konto). Supabase-Projekt-ID `myvknbqoxocpkagjnrjc`, URL `https://myvknbqoxocpkagjnrjc.supabase.co`, publishable Key `sb_publishable_FvEnlcSBsbL8B9By4EeesQ_EZB_2ArP` (öffentlich, darf im Browser stehen). |
| Arbeitsweise | Entwicklung lokal in `C:\Raetsel`; Veröffentlichung (Push, Pages, SQL in Supabase ausführen) macht der Kunde selbst. Copilot erhält keinen Zugriff auf private Konten (die `gh`-CLI ist nur bei einer Firmeninstanz angemeldet). Supabase war vom Entwicklungsrechner nicht erreichbar (SSL-Fehler, vermutlich Firmen-Proxy); automatisierte Tests laufen daher lokal gegen einen Ersatz, End-zu-End-Tests macht der Kunde. |
| Zugangsdaten | Legt der Kunde an und hinterlegt sie selbst (Umgebungsvariablen oder GitHub Secrets); keine Geheimnisse im Chat oder in Dokumenten. Im Browser nur der öffentliche (anon) Schlüssel. |
| Offen beim Kunden | GitHub-Konto/Repository mit Pages; Supabase-Konto/Projekt; Hauptsitzung auf Sonnet 5.5; Autopilot und Freigabe der Befehle. |
| Nur durch Menschen prüfbar | Smartphone-Tests (Chrome, Safari), Kundenabnahme, Lasttest mit 100 Spielern kurz vor der Feier. |
| Vorgehen | Neue Sitzungen starten mit DOC-001; Entscheidungen stehen in DOC-002 Abschnitt 2, Änderungen in DOC-007. |
| Änderungsablauf | Änderungswünsche werden als Anträge (OFF) in DOC-008 gesammelt, nie gelöscht, sondern mit Status und Verlauf geführt, und erst auf Anweisung des Kunden in einem Zug umgesetzt (Dokumente, Code und Konsistenzprüfung; Tests und neue Testdateien nur auf ausdrücklichen Wunsch). Bei Unklarheit wird vorher nachgefragt. Konfigurationsmanagement und Baselines: DOC-009. (AEN-012, AEN-013, AEN-014, geändert durch AEN-081) |
| Konsistenzregel | Nach jeder Änderung an Dokumenten oder Code wird die Konsistenz geprüft: jede ID genau einmal definiert (Matrix und historische Vorschläge ausgenommen), keine Referenz ohne Definition, lokale Links gültig, Versionen in Kopfzeile, Dokumentverzeichnis und Dokumenthistorie gleich. Automatisierte Tests sind optional und seit AEN-081 nur nach ausdrücklichem Wunsch beziehungsweise manuell auszuführen. (AEN-010, geändert durch AEN-081) |
| Altdateien | index.html, falsch.html, geloest.html, style.css, n8n-* sind nicht bewertet und gehören nicht zur Baseline. |

## OFF-070 – Freigabe und Rückverfolgbarkeit (17.11.2026)

Der Kunde hat OFF-070 ausdrücklich als zusammenhängendes Änderungspaket zur vollständigen Umsetzung freigegeben. PR #11 ist am 17.11.2026 in `main` gemergt; der historische Prozessverlauf bleibt unten erhalten. Visuelle Abnahme nach Veröffentlichung offen.

| Kunde | Software | Architektur | Tests | Änderung |
|---|---|---|---|---|
| KAN-070 | SWA-070 | ARC-070 | TST-S-070, TST-U-034/035 | Zähler ohne „erledigt“ |
| KAN-071 | SWA-071 | ARC-070 | TST-S-070/072 | Falschrückmeldung bleibt sichtbar |
| KAN-072 | SWA-072 | ARC-070 | TST-S-071/073, TST-U-036 | 3000-ms-Abschlussfeedback |

Keine Änderung von Supabase. Reale visuelle Abnahme nach Veröffentlichung offen.

## OFF-071 – Umsetzung und Rückverfolgbarkeit (19.11.2026)

Der Kunde gab die Umsetzung am 19.11.2026 mit „setze jetzt alles um“ frei. Die vollständigen Kundenanforderungen KAN-074 bis KAN-079, Softwareanforderungen SWA-074 bis SWA-079, Komponentenvertrag UNA-050 und Testfolgenanalyse mit TST-U-038, TST-S-077 und TST-K-020 stehen in DOC-002, DOC-004 und DOC-006.

| Kunde | Software | Architektur | Tests | Änderung |
|---|---|---|---|---|
| KAN-074 | SWA-074 | ARC-014, UNA-050 | TST-U-038, TST-K-020 | Mobile Abstände, Hierarchie, Kategorien |
| KAN-075 | SWA-075 | ARC-014, UNA-050 | TST-U-038, TST-S-077, TST-K-020 | Gruppenwortzeit und vorläufiger Platz mobil ausblenden; Spielrestzeit, Punkte/Fortschritt und finalen Platz behalten |
| KAN-076 | SWA-076 | ARC-014, UNA-050 | TST-U-038 | Linktext „Regeln“ |
| KAN-077 | SWA-077 | ARC-014, UNA-050 | TST-U-038, TST-K-020 | Mobile Einleitung entfernen; Aufgaben/Kategorien und Rollenhinweise erhalten |
| KAN-078 | SWA-078 | ARC-014, UNA-050 | TST-S-077, TST-U-038 | Bestenlistenlink nur in `anmeldung` ausblenden |
| KAN-079 | SWA-079 | ARC-014, UNA-050 | TST-U-038, TST-K-020 | Dynamische Gruppenbeschriftung unter Spielrestzeit |

Keine Daten-, Spielregel-, Rollen-, API-, Supabase- oder SQL-Änderung. Lokale Verifikation ist keine visuelle Kundenabnahme.
