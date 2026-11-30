# Testkonzept und Testspezifikation – Weihnachtsfeierspiel

**Dokument-ID:** DOC-006 | **Version:** 0.43 | **Datum:** 30.11.2026

**Status:** Entwurf; fachliche und technische Freigaben unverändert ausstehend.

[Übersicht, Statusbegriffe und Rückverfolgbarkeit](../ANFORDERUNGEN.md)

Maßgeblich für die hier definierten IDs. Anforderungen anderer Ebenen werden nur über ihre IDs referenziert. Die Abschnittsnummerierung ist dokumentlokal.

## 1. Testanforderungen auf allen Ebenen

### 1.1 Teststrategie und Nachweise

Alle Tests stehen initial auf **Geplant; nicht ausgeführt**. Regelabhängige Tests bleiben bis zur Entscheidung blockiert. Insbesondere gibt es vor ENT-013 keine behauptete bestandene Performanceanforderung.

Für jede Ausführung werden Test-ID, Datum, Softwareversion, Umgebung, Eingaben/Voraussetzungen, erwartetes und tatsächliches Ergebnis sowie Status (`bestanden`, `fehlgeschlagen`, `blockiert`) dokumentiert. Fehler verweisen auf die betroffenen Anforderungen. Testdaten verwenden künstliche Namen.

Unit-Tests prüfen Komponentenverträge; Integrationstests prüfen reale Schnittstellen, Rechte und Transaktionen; Systemtests prüfen Softwareverhalten; Kundenabnahme prüft das vollständige Spiel aus Sicht der Beteiligten.

### 1.2 Kundenabnahme

| ID | Abgedeckte KAN | Szenario / erwartetes Ergebnis |
|---|---|---|
| TST-K-001 | KAN-001 bis KAN-005 | Gäste öffnen per QR die Runde, geben Spitznamen ein und sehen denselben fünfminütigen Anmeldeschluss; kein installierter Client und kein Unternehmenszugang erforderlich. |
| TST-K-002 | KAN-006 bis KAN-010 | Anmeldung endet nach freigegebener Regel; jeder Teilnehmer erhält genau eine gültige Gruppe und sieht deren Namen sowie die erste Aufgabe. |
| TST-K-003 | KAN-011, KAN-012 | Gruppenmitglieder finden einander anhand der Spielinformationen, setzen persönliche Buchstaben zusammen und geben das Gruppenwort ein. |
| TST-K-004 | KAN-013, KAN-014 | Mehrere Gruppen lösen in festgelegter Reihenfolge; gespeicherte Plätze und Punkte entsprechen den freigegebenen Regeln. |
| TST-K-005 | KAN-002 | Veranstaltungsszenario mit 100 aktiven Spielern plus Steuerung funktioniert; ein zusätzlicher Teilnehmer wird verständlich abgewiesen. |
| TST-K-006 | KAN-015 | Abnahme der weiteren Kategorien nach ENT-007/ENT-008; konkrete Testfälle anschließend ergänzen. |
| TST-K-018 | KAN-073 | Eine reine Auswahlaufgabe ohne Zahleneingabe mit richtiger und falscher Auswahl spielen; je Gruppe wird nur eine Auswahl angenommen, richtige Antworten werden nach Dauer gewertet und falsche bleiben ohne Platzierung. Bestehende Schätzfrage mit Auswahl funktioniert unverändert. |
| TST-K-019 | KAN-070 bis KAN-072 | Fortschritt erscheint ohne „erledigt“; ein falsches Ergebnis mit Restversuchen bleibt bis zur nächsten Aktion sichtbar und bearbeitbar; abschließende Rückmeldung bleibt drei Sekunden sichtbar. |
| TST-K-016 | KAN-052 bis KAN-058 | Beamer zeigt Mitglieder und aktuelle Punkte einzeilig; Clusterfortschritt erscheint als `n/m` ohne „erledigt“, Schwierigkeitstags sind sichtbar; terminale Rückmeldung dauert drei Sekunden, Fehlversuche mit Restversuchen bleiben sichtbar; beliebige Admin-Wörter werden verteilt; Spieler-Beamer ist read-only; Aufgeben-Hinweise unterscheiden Start- und Folgeaufgaben. |
| TST-K-017 | KAN-059, KAN-060 | Smartphone-Spieleransicht im Hochformat und auf schmalem Display prüfen; klassische Beameransicht bei 1920×1080 und abweichendem 16:9-Fenster prüfen; Rang, Mitglieder, Punkte und Spielzeit live vergleichen; read-only und Scrollverhalten prüfen. |

### Wiederhergestellte Kundenabnahmetests

| Test-ID | Abgedeckte KAN | Szenario / erwartetes Ergebnis |
|---|---|---|
| TST-K-007 | KAN-016, KAN-017 | Schnell- und Vollmodus des Testläufers unterscheiden; Testgeheimnis wird außerhalb des Projekts gehalten und ein absichtlicher Treffer wird ohne Ausgabe des Geheimwerts gemeldet. |
| TST-K-008 | KAN-018, KAN-020 | Schätzfrage mit vier Auswahloptionen und Zahleneingabe abgeben; Aufgabenzeit und Schätzwertung prüfen; finale Wertung wird erst nach Spielende angezeigt. |
| TST-K-009 | KAN-021 bis KAN-024 | Aufgabeninhalt mit Bild und Antwortart bereitstellen; Spieler sieht Bild und Aufgabenstellung erst im vorgesehenen Aufgabenablauf. |
| TST-K-010 | KAN-025, KAN-026 | Aufgabenstatus und Admin-Gruppendetails nach richtigen, falschen und geschätzten Abgaben mit Antwort und Dauer vergleichen. |
| TST-K-011 | KAN-027 | Öffentliche Erklärseite aufrufen; Ablauf und Regeln sind ohne geheime Aufgabenlösungen zugänglich. |
| TST-K-012 | KAN-028 bis KAN-033 | Gruppenaufgabe und Folgeaufgaben nutzen; drei exakte Versuche, erhaltene Eingaben, Versuchsanzeige und konkrete Vorbereitungsmängel prüfen. |
| TST-K-013 | KAN-034 | Adminansicht auf dem vorgesehenen Monitor verwenden und QR-Code scannen; der QR-Code öffnet die Spielseite derselben Website. |
| TST-K-014 | KAN-035 | Mobile Spielerübersicht nach Gruppeneinteilung und Wortlösung prüfen; Gruppenname und Teilnehmer bleiben sichtbar, gelöste Wortinhalte fehlen. |
| TST-K-015 | KAN-036 bis KAN-047 | In einer Generalprobe Fehlversuche, Aufgeben, Zeitablauf, Beamer, Ergebnisexport und gespeicherte Vorbereitung prüfen; reale Supabase-/Geräteabnahme getrennt protokollieren. |

### 1.3 Software-/Systemtests

| ID | Abgedeckte SWA | Szenario / erwartetes Ergebnis |
|---|---|---|
| TST-S-001 | SWA-001, SWA-002 | Gültige/ungültige Rundenadresse sowie vollständiger Spielerablauf auf den festgelegten Smartphonebrowsern. |
| TST-S-002 | SWA-003, SWA-004 | Leerer Name, Wiederholung, Neuladen und parallele Anmeldung am Kapazitätsrand; keine Duplikate, höchstens 100 Spieler. Namenskollisionen nach ENT-010. |
| TST-S-003 | SWA-005, SWA-006 | Anmeldung vor, exakt bei und nach Frist; absichtlich verstellte Geräteuhr, spätes Öffnen und Wiederverbindung; Serverfrist bleibt verbindlich. |
| TST-S-004 | SWA-007, SWA-008 | Einteilung zulässiger Teilnehmerzahlen und freigegebener Ausnahmefälle; wiederholte Einteilung verändert bestehende Zuordnungen nicht. |
| TST-S-005 | SWA-009 bis SWA-012 | Falsches Wort, richtige Antwort, Wiederholung und parallele Antworten derselben/verschiedener Gruppen; serverseitige 3-s-Grenze (2999 ms abgewiesen, 3000 ms erlaubt); keine falschen oder doppelten Plätze/Punkte. |
| TST-S-006 | SWA-013 | 100 aktive Clients mit realen Anmeldungen, Phasenwechseln, Gruppenzuweisungen und Antwortspitzen; Messung gegen ENT-013, einschließlich Fehler- und Wiederverbindungsverhalten. |
| TST-S-007 | SWA-008, SWA-014, SWA-015 | Manipulierte Gruppen-/Punkteangaben, Zugriff auf Lösungen und fremde persönliche Daten sowie Spieleraufruf von Adminaktionen werden abgewiesen; Löschung nach ENT-012. |
| TST-S-008 | SWA-016 | Nach Spezifikation jeder weiteren Kategorie: gültige/ungültige Ergebnisse und Kategorienablauf; konkrete Testfälle anschließend ergänzen. |
| TST-S-037 | SWA-051, UNA-033 | Nicht fällige Statusabrufe und parallele Spielaktionen unter Last prüfen; Fristablauf bleibt atomar und nach Deadline wird keine Aktion angenommen. Reale Mehrverbindungs-/Lastmessung ist gesondert nachzuweisen. |
| TST-S-038 | SWA-052, UNA-034 | Gebündelte Rang-/Punkteberechnung gegen denselben Datenbestand mit den erwarteten Rängen und Punkten vergleichen; Rechte und Tie-Break-Regeln bleiben unverändert. |
| TST-S-039 | SWA-053, UNA-035 | Bei unverändertem Zustand wird keine vollständige DOM-Neuerzeugung ausgelöst; Serverzeit und lokale Countdowns werden trotzdem aktualisiert. |
| TST-S-040 | SWA-055, UNA-037 | Gültige und ungültige Schema-Markdown-Dateien prüfen; Zeilennummern, Warnungen und Kategorien-/Aufgabenreihenfolge entsprechen der Quelldatei. |
| TST-S-041 | SWA-056, UNA-038, UNA-039 | Importvorschau und Servervalidierung vergleichen; fehlerhafte Daten werden nicht übernommen und gültige Daten erst nach ausdrücklicher Bestätigung gespeichert. |
| TST-S-042 | SWA-057, UNA-040 | Kategorien per Tastatur und ARIA auf- und zuklappen; Reihenfolge und offener Zustand bleiben bei einem Statusabruf erhalten. |
| TST-S-043 | SWA-058, SWA-062, SWA-063 | Tokenbasierter Beamer und registrierter Spielerzugriff; anonym ohne Token abweisen; Mitgliedernamen nach Wortlösung sichtbar; beliebig lange und kurze Admin-Wörter vollständig und fair verteilen. |
| TST-S-044 | SWA-065, SWA-066 | Spieler- und Projektorlayout verwenden dieselben Ranglistendaten; Smartphoneansicht bleibt schmal und read-only; Projektoransicht nutzt 16:9 bei 1920×1080 ohne horizontales Scrollen. |

### 1.4 Architektur-/Integrationstests

| ID | Abgedeckte ARC | Szenario / erwartetes Ergebnis |
|---|---|---|
| TST-A-001 | ARC-001, ARC-002, ARC-003 | Bereitgestellte HTTPS-Seite erreicht Auth und Backend mit produktionsnaher Konfiguration; Anmeldung und Sitzungsfortsetzung funktionieren. |
| TST-A-002 | ARC-003, ARC-004 | Gleichzeitige Registrierungen und Lösungen gegen echte Datenbank; Constraints, Serialisierung und Rollback verhindern Überbelegung und halbe Ergebnisse. |
| TST-A-003 | ARC-002, ARC-003, ARC-005 | Direkte API-/Datenbankzugriffe als nicht angemeldeter Nutzer, Spieler und Admin; Rechte sind auch ohne die vorgesehene Oberfläche wirksam. |
| TST-A-004 | ARC-001, ARC-004, ARC-006 | Realtime-Abbruch und Wiederverbindung: UI holt verbindlichen Zustand; Daten bleiben bei Neuladen/Verbindungsabbruch persistent. |
| TST-A-005 | ARC-001 bis ARC-006 | Prüfung der gebauten öffentlichen Dateien auf geheime Lösungen/privilegierte Schlüssel; Lastlauf gegen tatsächliche Dienstlimits inklusive Auth, Realtime und Datenverkehr. |

### 1.5 Unit-/Komponententests

| ID | Abgedeckte UNA | Szenario / erwartetes Ergebnis |
|---|---|---|
| TST-U-001 | UNA-001 | Rundenauflösung, fehlende/ungültige Sitzung und gültige bestehende Sitzung; eindeutiger Einstieg ohne zusätzliche Identität. |
| TST-U-002 | UNA-002 | Namensvalidierung, geschlossene Runde, Kapazitätsgrenze und wiederholte Registrierung; korrekter fachlicher Fehler beziehungsweise einmaliger Teilnehmer. |
| TST-U-003 | UNA-003 | Uhr kontrollierbar simulieren: Start, 300-Sekunden-Grenze, abgelaufene Restzeit, Gerätezeitabweichung und ungültiger Phasenübergang. |
| TST-U-004 | UNA-004 | Teilnehmerzahlen von 0 bis 100 gegen freigegebene Regeln; jeder Teilnehmer genau einmal, kein Fremdteilnehmer, zulässige Größen oder expliziter Ablehnungsfall. |
| TST-U-005 | UNA-005 | Alle A–Z-Wortlängen und Gruppengrößen; vollständige Buchstabenmultimenge und möglichst gleichmäßige Verteilung, auch wenn einzelne Mitglieder keine oder mehr als zwei Buchstaben erhalten. |
| TST-U-006 | UNA-006 | Berechtigung, falsche/richtige und normalisierte Antworten nach ENT-005, bereits gelöste Gruppe; eindeutige Ergebnisse. Parallelitätsnachweis zusätzlich in TST-A-002. |
| TST-U-007 | UNA-007 | Alle zulässigen Plätze und ungültige Konfigurationen gegen freigegebene Punkteformel; deterministische Ergebnisse ohne stillschweigende Ersatzwerte. |
| TST-U-008 | UNA-008 | Zustandsdarstellung, Updates, Verbindungsfehler und erneuter Abruf; nur berechtigte persönliche Informationen sichtbar. |
| TST-U-009 | UNA-009 | Rollenprüfung und Löschumfang nach ENT-012; keine unberechtigte Mutation und keine Löschung außerhalb der gewählten Runde. |
| TST-U-034 | SWA-070, UNA-043 | Kategorien und Fortschrittskachel zeigen bei Null-, Teil- und Vollfortschritt ausschließlich `x/y`, ohne das Wort „erledigt“. |
| TST-U-035 | UNA-042, UNA-043, UNA-045 | Beamerzeile mit Klammern und Live-Punkten; Fortschrittsanzeige `Anzahl/Gesamtzahl` ohne das Wort „erledigt“; farbige Schwierigkeits-Tags; beliebige Wortlängen und gleichmäßige Buchstabenverteilung. |
| TST-U-036 | UNA-044 | Gemeinsame UI-Rückmeldezeit von 3000 ms und differenzierter Aufgeben-Hinweis für Starträtsel/Folgeaufgaben; die serverseitige Antwortdrosselung bleibt unabhängig. |
| TST-U-037 | SWA-073, UNA-049 | Parser, Vorbereitung, Adminpflege und Spielerformular erkennen `auswahl` ohne Lösung als reine Auswahl ohne Zahlenfeld; `auswahl` mit numerischer Lösung bleibt die bestehende Schätzfrage mit Auswahl. |

## 2. Testprotokolle

Ausführungsnachweise werden getrennt von dieser Spezifikation je ausgeführtem Testlauf unter `testprotokolle/` abgelegt. Ein Protokoll enthält die Angaben aus Abschnitt 1.1 und verweist auf die ausgeführten TST-IDs sowie den geprüften Dokument-/Softwarestand. Automatisierte Tests liegen unter `tests/` und tragen die TST-ID im Titel; ihre Ausführung ist seit AEN-081 optional und erfolgt nur auf ausdrücklichen Wunsch beziehungsweise manuell (`npm run test:schnell`, `npm test` oder GitHub Actions). Erster Lauf: [Lauf 001](../testprotokolle/lauf-001.md).

## Ergänzende Nachweise und Prüfungen OFF-065–068

| ID | Quelle | Prüfung / Status |
|---|---|---|
| TST-K-061 | KAN-061 | Projektor 1920×1080, 25 Gruppen, Namen/Punkte und rechte Statistik; Einzelprüfung offen. |
| TST-K-062 | KAN-062 | Spielleiter Live-Punkte/Platz/Fortschritt und kein Link; separate Kundenprüfung nicht dokumentiert. |
| TST-K-063 | KAN-063 | Weihnachtsdesign auf Pages; 15.11.2026 ausdrücklich abgenommen trotz Vorschauabweichung. |
| TST-S-067 | SWA-067, UNA-046 | Layout und Live-Daten; gezielte 25-Gruppen-Browserprüfung offen. |
| TST-S-068 | SWA-068, UNA-047 | Spielleiterübersicht zeigt Punkte, Platz und Fortschritt ohne Bestenlistenlink; vorhandene Aufgabenfunktionen bleiben nutzbar. CI #60 grün; Live-Gesamtwertung separat prüfen. |
| TST-S-069 | SWA-069, UNA-048 | CSS-Dekoration ohne SQL; CI #65 grün, visuelle Abnahme bestätigt. |
| TST-S-076 | SWA-073, UNA-049 | Import einer `auswahl`-Aufgabe ohne numerische Lösung; Verfügbarkeit mit vier Optionen und richtiger Option; eine gültige Abgabe wird abgeschlossen; richtige Antwort nach Dauer platziert, falsche ohne Punkte/Platz und keine Wiederholungsabgabe; vorhandene Schätzfrage mit Auswahl bleibt unverändert. |

CI-Nachweise: [#60](https://github.com/danieljesser80-ux/ETS_Raetsel/actions/runs/43736274332), [#65](https://github.com/danieljesser80-ux/ETS_Raetsel/actions/runs/43741697546). Keine Aussage über nicht ausgeführte Einzelprüfungen.

## OFF-070 – Aufgabenübersicht und Rückmeldung (17.11.2026)

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis | Nachweis |
|---|---|---|---|
| TST-S-070 | UI / Regression | Kategorie-Zähler und Fortschrittskachel zeigen nur `x/y` ohne „erledigt“. Nach falscher exakter Antwort bei weiteren Versuchen bleibt „Falsch“ sichtbar und das Formular editierbar. Nächste Antwort ersetzt die Rückmeldung. | `tests/web/views.test.js` prüft Anzeige und editierbare Eingabe; Zeitpersistenz manuell und durch Codeprüfung. |
| TST-S-071 | UI / Timing | Erfolgreiche oder endgültig falsche Abgabe bleibt 3000 ms sichtbar, dann Rückkehr zur Übersicht. Fehlantwort mit verbleibenden Versuchen bleibt länger als 3000 ms sichtbar, bis nächste Aktion erfolgt. | `tests/web/feedback.test.js` prüft die Zeitkonstante; Interaktionsablauf im Browser noch offen. |

**Abgrenzung:** Automatisierte DOM-Tests bestätigen nicht den gesamten zeitgesteuerten Ablauf im Browser. Keine Supabase-Änderung. CI-Nachweis nach Abschluss ergänzen.

**OFF-070 – ergänzende Grenz-/Fehlerfälle:** TST-S-072 prüft, dass wiederholte falsche Antworten mit Restversuchen den Fehler nicht automatisch entfernen und die Eingabe offen lassen; ein weiterer Versuch ersetzt die Meldung. TST-S-073 prüft abschließende richtige/falsche Antworten und das Gruppenwort auf 3000 ms Anzeige und danach Rückkehr/Schließen. TST-U-034/035 und TST-U-036 müssen an die neuen Sollwerte angepasst werden. Reale Browser-Zeitabläufe sind zusätzlich manuell zu verifizieren.

## OFF-070 – Testfolgenanalyse und Abschlussprüfung (17.11.2026)

**Anlass:** Vorzeitige Implementierung und zunächst unvollständige Testfolgenanalyse. Diese nachgeholte Prüfung dokumentiert die konkret identifizierten bestehenden Tests; eine lückenlose Einzelprüfung sämtlicher 561 Tests ist damit **nicht** nachgewiesen.

| Vorhandener Test | Alte Erwartung | Neue Erwartung | Ergebnis |
|---|---|---|---|
| `tests/web/off059-cache-ansichten.test.js`, TST-U-034 | Kategorie `Eins (0/2 erledigt)` | `Eins (0/2)` | angepasst |
| `tests/web/off064-aenderungen.test.js`, TST-U-035 | `Wissen (1/2 erledigt)` | `Wissen (1/2)` | angepasst |
| `tests/web/off064-aenderungen.test.js`, TST-U-036 | 1000 ms | 3000 ms | angepasst |
| `tests/web/off046-player-controller.test.js` | 1000-ms-Timeout auch bei wiederholbarer Fehlantwort | kein Timeout bei Restversuchen; 3000 ms bei Abschluss | TST-S-072/073 angepasst |
| `tests/web/views.test.js` | Text der Kategorie und Fortschritt | ohne `erledigt` | ergänzt |
| `tests/web/feedback.test.js` | Feedbackdauer | 3000 ms | angepasst |

**Grenz-/Fehlerfälle:** Restversuche 2 und 1, endgültiger Fehlversuch 0, richtige Antwort, Nullfortschritt, Teilfortschritt, Aufgabenabschluss. **Noch nicht separat belegt:** Zeitablauf Gruppenwort als vollständiger Controller-Test, visuelle Browserprüfung, Abbruch/Ansichtswechsel während Timer und vollständige Querschnittsprüfung aller Tests auf widersprüchliche Hartkodierungen.

**CI-Nachweis:** GitHub Actions #138, Commit `5092edeec2d3916059457bbd965e4a72c37b7b56`, erfolgreich. Dieser Nachweis gilt ausschließlich für diesen Commit; jede Dokumentationsänderung erfordert einen erneuten Lauf vor Merge.

**Freigabesperre:** Merge erst nach vollständiger Testfolgenanalyse, konsistenter Dokumentation und grüner CI auf dem finalen Commit. Die offene manuelle Browser-/Geräteabnahme ist als Abweichung nach Deployment zu dokumentieren.

**OFF-070 – weitere automatisierte Abdeckung:** TST-S-074 prüft die 3000-ms-Rückmeldung nach richtiger Gruppenwortlösung; TST-S-075 prüft, dass persistentes Feedback beim Öffnen einer anderen Aufgabe entfernt wird (`tests/web/off046-player-controller.test.js`). Nicht automatisiert geprüft: tatsächliche Browserdarstellung auf Mobilgeräten; visuelle Abnahme nach Deployment offen. Der frühere Zwischenstand mit nur 6 untersuchten Dateien wurde durch die vollständige Dateiinventur und Fundstellenbewertung im Abschnitt unten abgelöst. Vor Merge sind der finale grüne CI-Lauf und die Dokumentationskontrolle verpflichtend.

| Test-ID | Abgedeckte SWA/UNA | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-S-072 | SWA-071 | Wiederholte falsche Antworten mit Restversuchen entfernen die Meldung nicht automatisch und lassen die Eingabe bearbeitbar; eine neue Aktion ersetzt die Meldung. |
| TST-S-073 | SWA-072, UNA-044 | Abschließende richtige/falsche Folgeaufgabenantworten und richtige Gruppenwortlösung bleiben 3000 ms sichtbar; danach wird die Einzelansicht geschlossen. |
| TST-S-074 | SWA-072, UNA-044 | Richtige Gruppenwortlösung startet dieselbe 3000-ms-Rückmeldung wie terminale Folgeaufgabenantworten. |
| TST-S-075 | SWA-071, SWA-072, UNA-044 | Öffnen einer anderen Aufgabe während einer Rückmeldung entfernt den alten Timerzustand; eine veraltete Meldung wird nicht wiederhergestellt. |

## OFF-072 – Reine Auswahlaufgabe

**TST-U-037:** `tests/web/off058-aufgabenformat.test.js` prüft parserseitig den Typ `auswahl` ohne `Lösung`, vier Optionen und richtige Option; `tests/web/preparation.test.js` prüft die Vorbereitung ohne Zahl-Lösung; `tests/web/aen028-ansichten.test.js` prüft das Adminformular ohne Lösungsfeld sowie vier Auswahlfelder und kein Zahlenfeld in der Spieleransicht. Die Parser-/Ansichtsregression prüft außerdem, dass `auswahl` mit numerischer Lösung weiter die Schätzvariante bleibt.

**TST-S-076:** `tests/db/off058-import-ranking.test.js` prüft Server-Revalidierung und Import, `available=true` ohne Zahl-Lösung, Rückgabe von Optionen nach dem Öffnen, genau eine angenommene Auswahl, `correct` und `attempts_remaining=0`, exakte Zeitwertung richtiger Auswahlen, keine Platzierung bei falscher Auswahl sowie unveränderte Schätzungs-Auswahl. Eine erneute Abgabe wird mit `bereits_abgegeben` abgewiesen.

**TST-K-018:** Nach gemeinsamer Veröffentlichung von Webclient und Schema auf dem Kundenprojekt manuell prüfen; lokale Tests sind keine Live- oder Kundenabnahme.

**Nachprüfung 17.11.2026:** Die konkret geänderten Testdateien `off046-player-controller.test.js`, `off059-cache-ansichten.test.js`, `off064-aenderungen.test.js`, `views.test.js` und `feedback.test.js` wurden auf die Suchmuster `erledigt`, `1000`, `3000`, `feedback`, `Falsch` und `setTimeout` geprüft. In `off046-player-controller.test.js` wurde eine weitere hartcodierte Timeout-Schwelle (`t.ms >= 1000`) durch `ANSWER_FEEDBACK_MS` ersetzt. Die verbleibenden Zeitwerte `1000` und `13000` in diesem Test dienen ausschließlich der simulierten Serverzeit, nicht der Feedbackdauer. Die Dateinamenliste des gesamten Testbestands konnte über den verfügbaren Repository-Zugriff nicht vollständig abgerufen werden; die verpflichtende Einzelprüfung sämtlicher weiterer Tests bleibt offen. Ein grüner CI-Lauf ersetzt diese Prüfung nicht.

## OFF-070 – Testfolgenanalyse des vollständigen Dateibestands (17.11.2026)

**Inventur:** GitHub Actions #154 prüfte 45 Dateien unter tests/ (einschließlich Hilfsdateien). Davon wiesen 24 Dateien 186 Fundzeilen zu Statuswort, Rückmeldung, Fortschritt oder Zeitwerten auf. 563/563 automatisierte Tests bestanden. Die 21 übrigen Dateien zeigten keine Treffer der Suchmuster. Die 24 auffälligen Dateien wurden anhand der konkreten Fundstellen überprüft.

| Testdateien | Prüfung und Ergebnis |
|---|---|
| antwort.test.js; db/get-state-submit-rechte.test.js | 3000-ms-Drosselung für Gruppenwortantworten, keine UI-Rückmeldezeit; gültig |
| aufgaben.test.js; db/aen028-versuche.test.js; db/aufgaben.test.js | Antwortvalidierung, Versuche und serverseitige Wertung; durch OFF-070 nicht geändert |
| db/gruppengroesse.test.js; db/off037-konfiguration.test.js; db/phasen-admin.test.js; db/off058-import-ranking.test.js | „falsch“ bezeichnet Admincode, Fehlergrund oder Phase; keine Statuswort-Anzeige |
| db/off046-spielverlauf.test.js | Deadline, Exportstatus wrong und Serverzeit; unabhängig vom UI-Feedback |
| tools/konsistenz.test.js | Negativfälle zur Dokumentenkonsistenz, unabhängig von OFF-070 |
| web/aen028-ansichten.test.js | Fehlversuch bleibt offen; bestehende Erwartung mit OFF-070 vereinbar |
| web/api-texts-countdown.test.js; web/off046-countdown.test.js; zeit.test.js | Countdown und Zeitabgleich; 1000/3000 keine Feedback-Timer |
| web/desktop-qr.test.js; web/off037-admin.test.js | Adminansichten, simulierte Uhr und allgemeine Erfolgsmeldung |
| web/off046-seiten.test.js | Polling-Existenz; keine Feedback-Zeitdauer |
| web/spieler-kompakt.test.js | Gruppenwort-Fehleranzeige; keine widersprüchliche Zeitdauer |
| web/off059-cache-ansichten.test.js; web/views.test.js; web/off064-aenderungen.test.js | Aufgabenfortschritt und Kategorien; OFF-070-Erwartungen angepasst |
| web/feedback.test.js; web/off046-player-controller.test.js | 3000-ms-Abschlussfeedback, persistente Fehlversuche, Ansichtswechsel; OFF-070-Erwartungen angepasst |

**Befund:** In den untersuchten Fundstellen keine weiteren widersprüchlichen Erwartungen festgestellt. Der veraltete Testtitel zum Wort „erledigt“ in web/off064-aenderungen.test.js wurde inzwischen korrigiert. Die automatisierte Suche ist eine heuristische Inventur und keine Garantie für semantische Vollständigkeit. Vor Merge: erneuter grüner Testlauf auf dem endgültigen Commit sowie Dokumentations-/Rückverfolgbarkeitsprüfung.

## OFF-071 – Testfolgenanalyse und Testfälle (19.11.2026)

**Inventur:** Die vorhandenen UI-Tests und `tests/` wurden auf alte Beschriftungen, Platz-/Zeitangaben, Linktexte, Kategorien, Rollentexte und Phasenverhalten geprüft. Betroffene Erwartungen:

| Testdatei / Test-ID | Vorhandene Erwartung | Anpassung / erwartetes Verhalten |
|---|---|---|
| `tests/web/views.test.js` | „Vorläufig Platz 2“ als Erfolgstext | Provisorischen Platz als eigenes semantisches Element prüfen; mobile Sichtbarkeit folgt dem Breakpoint. Punkte, Spielrestzeit und Abschlussplatz bleiben. |
| `tests/web/spieler-kompakt.test.js` | „Wort gelöst! Vorläufig Platz 2“ in der kompakten Übersicht | Keine unbedingte sichtbare Platzbehauptung für mobile Ansicht; Erfolgsstatus und übrige Aufgaben-/Mitgliederanzeige bleiben. |
| `tests/web/erklaerung.test.js` | Navigationstext passend zu „Spiel“, „Ablauf“ oder „Erklärung“ | Exakten Text „Regeln“ prüfen; `erklaerung.html` und Navigation bleiben unverändert. |
| `tests/web/off059-cache-ansichten.test.js` | Aufklappbare Kategorien, ARIA und Tastatur | Erwartungen bleiben bestehen; kein Zuklappen oder Bedienverlust durch kompakteres Styling. |

Es gab zuvor keine gezielten Assertions für Gruppenwortzeit in der Spielerübersicht, den Bestenlistenlink in der Anmeldephase, die mobile Gruppenbeschriftung oder die mobile Entfernung der Einleitung; diese Fälle sind neu abzudecken. OFF-070-Feedback, Admin-/Beameransichten, Aufgabeninhalte, Datenbank-/API-Verträge und Wertung bleiben unberührt.

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-038 | Unit/UI | Mobile-spezifische Markierungen, dynamische Gruppenbeschriftung, Erfolg ohne mobilen Vorläufig-Platz, Punkte/Fortschritt und finaler Platz; Link nur in `anmeldung` verborgen; statischer Regellink exakt „Regeln“. |
| TST-S-077 | System/UI | Anmeldephase blendet den Bestenlistenlink aus, andere Phasen behalten die bisherige Sichtbarkeit; Gruppenwort- und Abschlusszustand zeigen keine Gruppenwortzeit im mobilen Bereich und ändern weder Aktionen noch Zustände. |
| TST-K-020 | Kundenabnahme | Nach Deployment auf schmalen Smartphones: Design, Umbruch langer Gruppennamen, Informationshierarchie, Lesbarkeit, Spielrestzeit, Punkte/Fortschritt, finale Platzierung, Kategorien und Rollenhinweise prüfen. Desktop, Admin, Bestenliste und Beamer unverändert vergleichen. |

**Grenze automatisierter Tests:** DOM-Tests beweisen weder tatsächliches CSS-Layout noch Lesbarkeit/Umbruch auf Geräten. Dafür TST-K-020 manuell durchführen; keine Live-Datenänderung, Supabase-Änderung oder Spielzustandsänderung ist erforderlich.

## OFF-073 – Zeilenumbrüche im Aufgabentext

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-039 | Unit/UI | Synthetischen mehrzeiligen Aufgabentext mit Leerzeilen und nummerierten Zeilen einlesen und in der Spieler-Einzelansicht darstellen. Text bleibt unverändert und HTML-artige Eingaben bleiben Klartext. Das Textelement erhält eine CSS-Darstellung, die Zeilenumbrüche erhält und automatischen Umbruch erlaubt. Bestehende Parserprüfung TST-S-040 bleibt gültig. |
| TST-K-021 | Kundenabnahme | Nach Veröffentlichung auf Smartphone und Desktop eine Aufgabe mit Zeilenumbrüchen, Leerzeile und nummerierten Zeilen öffnen; Darstellung und automatischen Umbruch langer Zeilen prüfen. |

DOM-/CSS-Tests belegen keine tatsächliche optische Darstellung im Browser; TST-K-021 bleibt bis zur Kundenprüfung offen.

Lokaler Ausführungsnachweis: [Lauf 011](../testprotokolle/lauf-011.md).

## OFF-074 – Punktestaffeln

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-040 | Unit/UI | Die neuen Standardstaffeln liefern für Leicht `15,13,11,9,7,6,5,4,3,2,2`, Mittel `30,26,22,19,16,13,11,9,7,6,5` und Schwer `45,39,34,29,24,20,17,14,11,9,8`. `pointsForRank` wertet Rang 10 und Rang 11+ passend aus; neun Einträge behalten Rang 9+ als bisherigen Restwert. Eine zehnteilige Staffel wird abgewiesen. Die Adminansicht zeigt Plätze 1–10 und 11+; bei einer Altstaffel erscheinen deren bisherige Restpunkte in den zusätzlichen Zeilen. Speichern sendet elf Werte je Schwierigkeit. |
| TST-S-078 | Software/DB | Neue Runden erhalten die elfteiligen Defaults und den Übernahmemarker; nach individuellen Änderungen bleiben die Staffeln bei Schemawiederholung und `admin_reset` erhalten. Bei einem Altstand ohne Marker ersetzt das Schema in beiden zulässigen Phasen alle drei gespeicherten Staffeln einmalig, erhöht die Konfigurationsrevision nur bei Änderung und erhält andere Einstellungen. Wiederholung, spätere Anpassung und Reset erhalten die Staffel; der Admincache erkennt eine neue Revision. In allen späteren Phasen wird die ausstehende Übernahme ausdrücklich abgewiesen und Werte und Revision bleiben unverändert. Nach Rückkehr zu einer zulässigen Phase ist die Übernahme möglich. Neunwertige Staffeln bleiben gültig und behalten Rang 9+; elfwertige Staffeln, Rang 10/11+ sowie ungültige Längen, Reihenfolgen und Werte prüfen. |
| TST-K-022 | Kundenabnahme | Auf einem Teststand mit alter gespeicherter Staffel und einer noch nicht eingeteilten Runde das aktualisierte Schema ausführen und die einmalig übernommenen Kundenvorlagen, Admin-Eingaben und öffentliche Anleitung vergleichen. Nach eigener Änderung Schema erneut ausführen und Erhalt prüfen; ein Reset darf spätere Einstellungen nicht überschreiben. Ein bereits eingeteilter Teststand muss die ausstehende Übernahme mit Fehler ablehnen. Keine Live-Spielrunde oder Datenänderung an der Veranstaltung. |

DOM-/PGlite-Tests belegen nicht die Abnahme auf dem Kundenstand; TST-K-022 bleibt bis zur Kundenprüfung nach Schemaausführung offen.

## OFF-076 – Klarere Spieleransicht

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-041 | Unit/UI | Nach Abschluss des Gruppenworts zeigt ein Spielleiter den hervorgehobenen nächsten Schritt „Wähle ein offenes Rätsel“, Mitglieder einen Wartehinweis mit bekanntem Spielleiternamen. Der Statusblock beschriftet Punkte und Rätselfortschritt; die Platzspalte bleibt mobil ausblendbar. Aufgaben erhalten aus dem bestehenden Zustand die kompakten Klassen/Textzustände `Noch offen`, `Zeit läuft`, `Richtig`, `Falsch`, `Aufgegeben` oder `Geschätzt`. Der vorhandene Öffnen-Handler bleibt unverändert. Aufgeben bleibt ein nativer Button mit gleichem Handler, erhält aber die Klasse für eine sekundäre Darstellung. Andere Ansichten und die unvolle Gruppenwortphase bleiben frei von diesen neuen Strukturelementen. |
| TST-S-079 | Software/UI | Eine gerenderte aktive Spieleransicht behält Gruppen-, Zeit-, Fortschritts-, Aufgaben- und Rolleninformationen, während nächster Schritt und Aufgabenstatus im DOM eindeutig auffindbar sind. Die neue Hierarchie gilt nur bis 40 rem; Tastaturfokus, Buttontypen, vorhandene Aktionen, Polling-Aktualisierung und vorhandene Desktopstruktur bleiben erhalten. |
| TST-K-023 | Kundenabnahme | Auf einem aktuellen Smartphone die veröffentlichte Spieleransicht als Spielleiter und Mitspieler prüfen: nächster Schritt sichtbar, Statuskarten schnell unterscheidbar, Fortschritt lesbar, Primär- und Aufgeben-Aktion eindeutig verschieden und keine horizontale Überbreite. Anschließend eine Aufgabe öffnen, abgeben und beenden; Spielablauf und Berechtigungen vergleichen. |

## OFF-078 – Gruppenbanner

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-K-024 | Kundenabnahme | Nach Veröffentlichung in allen Gruppenphasen prüfen, dass „DEINE GRUPPE:“ über dem wesentlich größeren Namen auf dem Weihnachts-/Tannenbild erscheint. Lange Gruppennamen müssen umbrechen. In keiner Spielerphase darf ein Link zur Bestenliste vorhanden sein; separate Admin-/Beameröffnung bleibt funktionsfähig. |

## OFF-081 – Admin-Link und Schnellstart

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-K-025 | Kundenabnahme | Auf Adminseite vor und nach Anmeldung prüfen, dass „Anleitung öffnen“ sichtbar ist und zur Erklärung führt. Dort auf Smartphone und Desktop die ersten beiden Bereiche prüfen: Spieler-Schnellstart mit fünf Schritten, danach Admin-Schnellstart mit sechs Schritten, anschließend die bisherigen Detailregeln. Alle Texte müssen ohne Geheimnisse und ohne horizontale Überbreite lesbar sein. |

## OFF-079 und OFF-080 – Rangansicht und Wortvorbereitung

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-K-026 | Kundenabnahme | Während der Rätselphase als Spielleiter eine richtige, falsche und geschätzte Aufgabe prüfen: Aufgabenstatus ohne laufenden Aufgabenplatz. Kopf zeigt nur Gesamtplatz „n von m Gruppen“ und „Rätsel fertig“, keine Punkte. Als Nicht-Spielleiter muss auf dem Smartphone die aktuelle Rangliste mit eigener Markierung, Platz und Punkten direkt in der Spieleransicht erscheinen. Nach Spielende bleiben finale Punkte sichtbar. |
| TST-K-027 | Kundenabnahme | Bei Gruppengröße 2 und beliebig langen A–Z-Wörtern darf Vorbereitung nicht „Kein passendes Wort …“ melden. Ungültige Zeichen, leere Wortliste, Duplikate oder wirklich unpassende Teilnehmerzahl müssen weiterhin verständlich abgewiesen werden. |

## OFF-082 – Monitor-Präsentation

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-K-028 | Kundenabnahme | Präsentation auf etwa 1280×720, 1920×1200 und mindestens einer schmalen Ansicht prüfen: genau vier Ablaufstationen, QR rechts beziehungsweise danach, keine Überlagerung, keine großen Leerflächen und keine horizontale Seitenrolle. Ablaufkarten und Punktetabelle nutzen die linke Fläche, der QR die rechte Bildschirmhöhe. Tabelle zeigt 1–10 und 11+ sowie Leicht/Mittel/Schwer mit aktuellen gespeicherten Werten. Rollen-, Öffnungszeit-, Versuchs- und Vorläufigkeitshinweise sind sichtbar; ohne Konfiguration erscheint eine verständliche Fehlermeldung statt erfundener Punkte. |

## OFF-083 – Einheitliche Erfolgsmeldung

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-042 | Unit/UI | Gruppenwort-Feedback und dauerhafter Zustand verwenden: richtig `✓ Richtig`, falsch `✗ Falsch – Erneut versuchen.`, aufgegeben `Aufgegeben – 0 Punkte`; keine Meldung enthält `Wort gelöst!`, `Leider falsch`, `Vorläufig Platz` oder Sonderpunkte. Folgeaufgaben verwenden `✓ Richtig` beziehungsweise `✗ Falsch – …` mit Restversuchen. Folgeaktionen, Spielleiterbestimmung und Rangliste bleiben vorhanden; finales Ergebnis nach `aufgabe_abgeschlossen` bleibt unverändert. |

## OFF-084 – Rangabruf und Vertragsabgleich

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-S-079B | Software/DB/UI | `get_state` liefert für eine Gruppe dieselbe Gesamt-Rangliste wie `beamer_state`; Spielercontroller ruft im normalen Refresh keinen separaten `beamerState` mehr auf. Fehlt das neue Feld, wird die Rangliste mit verständlicher Fehlermeldung ersetzt und Spielaktionen bleiben möglich. Leere, aber vorhandene Rangliste wird nicht als Fehler behandelt. |

## OFF-085 – Verständliche Betriebswarnungen

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-043 | Unit/UI | `reasonText('falsche_phase', context)` liefert je Aktion eine verständliche Meldung. Punktestaffelfehler nennt 9 oder 11 Werte. Nach `uncertain` zeigt der nächste erfolgreiche Refresh „Verbindung wiederhergestellt … nicht erneut senden“; Rang-/Spielzustand bleibt unverändert. |
| TST-S-080 | Software/UI | Ohne `automatic_end_ready` zeigt Vorbereitung neben dem normalen Listenpunkt eine stark markierte Betriebswarnung, die vor Gruppenbildung und Start ausdrücklich auf Cron-Einrichtung hinweist. |

## OFF-086 – Rollen-, Zeit- und Startklarheit

| Test-ID | Ebene | Prüfschritte / Soll-Ergebnis |
|---|---|---|
| TST-U-044 | Unit/UI | Spielleiter erhält nach gelöstem oder aufgegebenem Gruppenwort genau ein sichtbares `DU BIST SPIELLEITER`-Abzeichen; Nicht-Spielleiter keines. Countdown erhält ab 300 Sekunden `warning`, ab 60 Sekunden `urgent` und passende Texte. |
| TST-S-081 | Software/UI | „Gruppen einteilen“ ist geschlossen und mit `automatic_end_ready=true` aktivierbar; bei `false` deaktiviert. Die Cron-Warnung bleibt sichtbar. Übergang zu true aktiviert den Button ohne weitere Aktion. |
