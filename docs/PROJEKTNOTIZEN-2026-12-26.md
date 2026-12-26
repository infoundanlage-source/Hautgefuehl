# Hautgefühl · Anforderungen und Projektentscheidungen

**Stand 26.12.2026 · Testphase**  
Dieses Protokoll trennt die Vorgaben des Salons von technischen Vorschlägen. Es beschreibt den Zielzustand. Die Berechtigungen und die dauerhafte Speicherung sind im geprüften Stand noch offen.

[App-Check mit Testfällen und zwei Entwürfen](Hautgefuehl-App-Check.pdf) · [Geprüfter Stand 7465881](https://github.com/infoundanlage-source/Hautgefuehl/tree/74658811ba8018807862313ab076d0cff9f5b4b4)

**Wichtig für die weitere Entwicklung:** Die spätere Entscheidung des Salons gilt vor den Ideen im PDF. Die intelligente Warteliste und die Instagram-Integration entfallen. Auch „Früher frei?“, automatische Nachrückangebote und die dazugehörigen Entwürfe im PDF sind damit überholt. Die frühere Google-Anleitung ist keine Freigabe für den Betrieb mit Kundendaten.

## 1. Was der Salon braucht

Hautgefühl soll sich bei Buchung und Terminverwaltung an Planity orientieren und das eigene Erscheinungsbild behalten. Im Mittelpunkt stehen die Onlinebuchung und die tägliche Arbeit der drei Mitarbeiterinnen. Kunden- und Umsatzdaten sind besonders vertraulich zu behandeln.

- **Meine Termine ist die Grundeinstellung.** Bei jedem Einstieg in den Adminbereich sieht die angemeldete Mitarbeiterin zuerst ihren eigenen Kalender. Eine zuvor gewählte Teamansicht darf diese Vorgabe nicht überschreiben.
- Jede Mitarbeiterin kann die Termine der anderen einzeln filtern und deren Belegung einsehen. Fremde Termine sind ausnahmslos schreibgeschützt. Ein Filter ändert niemals die Berechtigungen.
- Vorgesehene Filter sind **Meine Termine**, **Regina**, **Selma**, **Anna** und **Alle**. In der Gesamtansicht bleiben nur die eigenen Termine bearbeitbar.
- Die bisherige Zuordnung lautet Regina für Laser & Tattoo, Selma für Wimpern & Gesicht und Anna für Nägel & Fuß.
- Die Warteliste entfällt angesichts der Größe des Kundenstamms. Eine Instagram-Anbindung wird ebenfalls nicht benötigt.

## 2. Vorgeschlagenes Schutzkonzept

Persönlicher Zugang je Mitarbeiterin. Die folgende Auslegung der reinen Ansicht schützt Kundschaft und Umsätze. Die genaue Sichtbarkeit der Daten und etwaige Sonderrollen sind vor Umsetzung zu bestätigen.

| Funktion | Eigener Kalender | Kalender einer Kollegin |
|---|---|---|
| Datum, Beginn und Ende | Sichtbar | Nur Zeitblock „Belegt“ |
| Termin anlegen, ändern, verschieben oder stornieren | Erlaubt | Gesperrt |
| Name, E-Mail, Telefon | Nur bei eigener Zuständigkeit | Verborgen |
| Behandlung, Verlauf, Notizen und Bilder | Nur soweit erforderlich und freigegeben | Verborgen |
| Preise im Termin, Zahlungen und Umsätze | Eigene Werte | Verborgen |
| Tages-, Monats- und Jahresauswertung | Eigene Werte | Verborgen |

Beispiel: Regina sieht bei Selma von 10 bis 11 Uhr „Belegt“. Sie erhält weder den Kundennamen noch die Leistung oder den Betrag. Ein Wechsel zu „Alle“ erweitert ihre Rechte nicht.

Eine übergeordnete Rolle mit Vollzugriff wurde nicht beauftragt. Zu klären sind die Rechte für gemeinsame Kundinnen, Vertretungen, Preise, Aktionen, Exporte und eine mögliche Gesamtauswertung.

### Technische Empfehlungen vor dem Echtbetrieb

- Eigene Konten, Zwei-Faktor-Anmeldung, automatische Sitzungssperre bei Inaktivität und sichere Benutzerwechsel auf gemeinsam genutzten Tablets.
- Zugriffsrechte auf dem Server bzw. in der Datenbank durchsetzen. Der Teamkalender erhält nur Belegungszeiten. Vertrauliche Felder dürfen nicht im Hintergrund an fremde Geräte übertragen werden. Das gilt auch für Suche, Exporte, Statistiken und Echtzeitmeldungen.
- Verschlüsselte Übertragung und Speicherung, sparsame Änderungsprotokolle, regelmäßige Sicherungen und getestete Wiederherstellung. Keine vertraulichen Termindetails in Sperrbildschirmmeldungen.
- Test und Produktion trennen. Nur fiktive Testdaten verwenden. Keine echten Kundendaten, Umsätze, Zugangsschlüssel, Datenbankexporte oder vertraulichen Chatprotokolle in das öffentliche Repository aufnehmen.
- Vor dem Start Datenzwecke, Rechtsgrundlagen, Informationspflichten, Löschung und Aufbewahrung je Datenart klären. Auftragsverarbeitung, Unterauftragnehmer und internationale Datenübermittlungen prüfen. Behandlungshinweise mit Gesundheitsbezug und Fotos gesondert bewerten.

## 3. App-Check und offene Fehler

Lokaler Chromium-Test der unveränderten React-Komponente mit separater Startseite und Testdaten. Google-Dienste wurden simuliert. Keine Aussage über eine live geschaltete Instanz. Alle 24 Leistungen waren korrekt zugeordnet. Mitarbeiterfilter, reguläre Umbuchung und Storno funktionierten lokal.

| Priorität | Beobachtung | Erwartetes Ergebnis |
|---|---|---|
| Vor Echtbetrieb | Zwei getrennte Sitzungen erhielten für denselben Termin eine Zusage. Nach Neuladen fehlte die Buchung. E-Mail und Telefon fehlten im Termineintrag. | Zentral speichern und überlappende Reservierungen derselben Fachkraft auch bei gleichzeitigen Anfragen verhindern. |
| Vor Echtbetrieb | Pro ist ohne Anmeldung erreichbar. Die Google-Vorlage würde bei der dokumentierten öffentlichen Freigabe Kontaktdaten herausgeben. | Zugriff je Konto erzwingen. Öffentliche Buchungsansicht erhält nur verfügbare Zeiten und öffentliche Leistungsdaten. |
| Vor Echtbetrieb | „Bestätigung gesendet“ ohne Versand. Die separate Google-Vorlage meldete auch im simulierten Fehlerfall Erfolg. | Buchung und Versand getrennt bestätigen. Erneuter Versand erzeugt keinen weiteren Termin. |
| Hoch | Um 14:15 war 09:00 am selben Tag buchbar. Beim Monatswechsel wurde der 31.02.2027 bestätigt. | Nur gültige künftige Zeiten anbieten. Auswahl beim Monatswechsel zurücksetzen. |
| Hoch | Wechsel von 30 auf 120 Minuten ließ eine Überschneidung bei Anna zu. Umbuchen auf einen gesperrten Sonntag gelang. Im Adminbereich sprang Dezember 2026 direkt auf Dezember 2027. | Datum, Fachkraft, Öffnungszeiten und gesamte Dauer bei jeder Änderung sowie vor dem Speichern prüfen. |
| Hoch | Zweite Buchung zeigte alte Bestätigung mit neuer Fachkraft und „undefined €“. Gelöschte Leistung im offenen Entwurf führte zum Absturz. | Entwürfe zurücksetzen und nicht mehr verfügbare Leistungen abfangen. |
| Hoch | Juni-Aktion im Dezember sichtbar, 20 % auf 25 € ergaben weiterhin 25 €. Negative Preise und Dauern möglich. | Gültigkeit und Rabattregeln festlegen, Endpreis konsistent berechnen, Eingaben prüfen. |
| Mittel | Vergangene Termine standen vor künftigen. Geplanter Wert erschien als Umsatz. | Chronologisch sortieren, gebuchte Leistungen und tatsächliche Zahlungen trennen. |
| Mittel | Kontaktfelder ragten bei 360 Pixel Breite rechts heraus. Die Desktopansicht blieb auf 430 Pixel begrenzt. | Formulare mobil prüfen und Platz für die Teamansicht nutzen. |
| Entwicklung | Build ohne index.html fehlgeschlagen, npm start und ESLint-Konfiguration fehlen. Versionsangaben weichen ab. | Startdateien, Skripte und Anleitung abstimmen. Build und Tests aus frischer Projektkopie prüfen. |

## 4. Produktideen und bestehender Funktionsumfang

Weiterführen bzw. fertigstellen: Leistungswahl mit Preis und Dauer, Fachkraftzuordnung, Kalender, Kontaktdaten, Terminbestätigung, Google-Kalender-Link, Aktionen, Leistungsverwaltung sowie Anlegen, Umbuchen und Stornieren.

**Vorschläge zur Auswahl, noch nicht beschlossen**

- Tages-, Wochen- und Monatsansicht. Auf dem Tablet drei Spalten nebeneinander, mobil schnell zwischen Personen wechseln.
- Individuelle Arbeitszeiten, Pausen, Urlaub, Krankheit und Raumbelegung. Freie Zeiten so anbieten, dass möglichst wenig unbrauchbare Lücken entstehen.
- „Wie beim letzten Mal“ mit den nächsten freien Zeiten. Fachkraft direkt bei der Leistung zeigen und den separaten Bestätigungsschritt dafür einsparen.
- Kombitermine mit Gesamtpreis, Endzeit und Puffer, zum Beispiel Wimpern bei Selma und anschließend Maniküre bei Anna.
- Geschützte Kundenkartei mit Verlauf, verwendeten Produkten, Notizen und optionalen Vorher-Nachher-Fotos nach gesonderter Freigabe.
- Erinnerungen per Push mit Bestätigung, Umbuchung und Storno. Persönliche Umsatzstatistiken je Zeitraum.
- Installation als PWA auf Smartphone, Tablet und PC.

## 5. Technische Optionen und offene Entscheidung

React ist vorhanden. GitHub bleibt für die Versionsverwaltung vorgesehen. Netlify und PWA sind Vorschläge. **Datenbank und Hosting wurden noch nicht entschieden.**

| Option | Nutzen und Aufwand |
|---|---|
| Google Sheets mit Apps Script | Bisherige Vorlage. Teamrechte, verbindliche Reservierungen und Synchronisation erfordern eigene Logik. Die vorhandene Vorlage vor einem Einsatz überarbeiten. |
| Supabase Cloud, Region Frankfurt | Verwaltetes PostgreSQL mit Auth, Echtzeitfunktionen und Datenbankregeln. Konkrete Region, Vertrag und mögliche internationale Zugriffe prüfen. |
| Supabase auf deutschem Mietserver | Diskutierte Präferenz bei gesicherter Wartung. Mehr Kontrolle über den Betrieb, eigene Verantwortung für Updates, Überwachung, Absicherung und Wiederherstellung. |
| Eigener Server im Salon | Direkte Kontrolle vor Ort. Zusätzlich für Strom, Internet, physische Sicherheit und Ausfallschutz sorgen. |

Supabase ist für die unterschiedlichen Lese- und Schreibrechte interessant. Row Level Security kann Änderungen an die angemeldete Mitarbeiterin binden. Für fremde Zeitblöcke braucht es eine auf die erlaubten Felder beschränkte Datenansicht. Überschneidungen sind mit einer eigenen Datenbankregel zu verhindern. Diese Schutzmaßnahmen müssen eingerichtet und geprüft werden. Der Serverstandort allein garantiert keine DSGVO-Konformität.

[Supabase Auth](https://supabase.com/docs/guides/auth) · [Datenbankrechte](https://supabase.com/docs/guides/database/postgres/row-level-security) · [Datenschutz](https://supabase.com/docs/guides/security/gdpr-compliance) · [Datenübermittlungen](https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq) · [Apps Script](https://developers.google.com/apps-script/guides/web)

## 6. Empfohlene Abnahme vor dem Pilotbetrieb

1. Reproduzierbaren Start und Build herstellen. Kalenderfehler mit automatisierten Tests absichern.
2. Rechte und Hosting klären, dann drei Testkonten einrichten. Für jedes Konto die Grundeinstellung und alle Filter prüfen. Fremde Daten dürfen weder in der Ansicht noch in den übertragenen Daten oder Auswertungen auftauchen.
3. Eigene Termine ändern und fremde Änderungen zuverlässig ablehnen. Beim Benutzerwechsel dürfen keine Daten der vorherigen Sitzung sichtbar bleiben.
4. Denselben Zeitraum auf zwei Geräten gleichzeitig buchen. Nur eine Zusage darf entstehen. Auf beiden Geräten muss nach Neuladen derselbe Stand erscheinen.
5. Mailfehler, Rabatte, Stornos, persönliche Umsatzsummen und Wiederherstellung aus einer Testsicherung prüfen. Erst danach über den Einsatz mit Echtdaten entscheiden.
