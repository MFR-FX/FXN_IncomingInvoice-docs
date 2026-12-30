---
title: "Datenschutzerklärung — Incoming Invoice AI"
permalink: /legal/privacy-statement/
---

# Datenschutzerklärung — Incoming Invoice AI

[English version]({{ site.baseurl }}/en/legal/privacy-statement/)

**Anbieter:** fx-its (Marco Frerix)  
**Kontakt:** support@fx-its.de  
**Stand:** 2026-12-30

---

## 1. Überblick

FXI Incoming Invoice AI ist eine Erweiterung für Microsoft Dynamics 365 Business Central, die Eingangsrechnungen mit Azure AI Document Intelligence ausliest und daraus ungebuchte Einkaufsrechnungen vorschlägt. Die Azure-Ressource betreibt der Kunde selbst. Diese Erklärung gilt auch für FXI Core, die Bibliotheks-Erweiterung, die als Abhängigkeit mitinstalliert wird. Sie beschreibt, welche Daten verarbeitet werden, wohin sie gehen und welche Rechte betroffene Personen nach der DSGVO haben.

## 2. Verantwortlicher und Auftragsverarbeiter

Zwei Rollen sind zu unterscheiden.

**Kundendaten.** Für personenbezogene Daten, die mit der App verarbeitet werden, ist die Organisation verantwortlich, die die Erweiterung in ihrer Business-Central-Umgebung installiert und betreibt. fx-its greift nicht auf Daten in dieser Umgebung zu. Sollte fx-its im Rahmen des Supports darauf zugreifen, geschieht dies nur als Auftragsverarbeiter auf Grundlage eines Auftragsverarbeitungsvertrags nach Art. 28 DSGVO, der vor dem Zugriff geschlossen wird.

**Diagnose-Telemetrie, Support, Vertriebskontakte und Dokumentationsseite.** Für die Telemetrie nach Ziffer 5 und die personenbezogenen Daten nach Ziffer 6 (Supportanfragen, Anfragen über „Kontakt“ in AppSource, Angebote und Verträge, Besuche dieser Dokumentationsseite) ist verantwortlich:

fx-its — Marco Frerix  
Arlberger Straße 32, 47249 Duisburg, Deutschland  
E-Mail: support@fx-its.de

## 3. Von der Erweiterung verarbeitete Daten

- **Eingehende Belege:** die Anhänge (Rechnungsdateien) sowie Felder der App wie KI-Status, Anforderungs-ID, Zeitstempel und Fehlermeldung.
- **Ergebnis der Auslesung:** Name, USt-IdNr. und IBAN des Lieferanten, Rechnungs- und Bestellnummer, Daten, Währung, Beträge, Rechnungszeilen, Konfidenzwerte sowie die Zuordnung zu Kreditor, Sachkonto und Einkaufsrechnung.
- **Nachweis freigegebener Abweichungen:** Benutzer, Zeitpunkt, Abweichung und Beträge.
- **Einkaufsrechnungen:** ungebuchte Standardbelege von Business Central.
- **Einrichtung und Zugangsdaten:** Endpunktadresse und Client-ID; das Client-Secret liegt im geschützten Speicher von Business Central (Isolated Storage).
- **Aktivitätsprotokoll (FXI Core):** Zeitpunkt, Benutzer, Methode, HTTP-Status, Dauer, Fehlertext und Referenz je Aufruf. Inhalte von Anfrage und Antwort werden nur gespeichert, wenn der Kunde **Nutzdaten speichern** einschaltet (standardmäßig aus).

Diese Daten bleiben in der Business-Central-Umgebung des Kunden, mit Ausnahme der Übermittlung nach Ziffer 5 einschließlich der technischen Telemetrie. Die App bucht nichts; die ausgelesenen Werte sind Vorschläge, die ein Benutzer prüft.

## 4. Speicherdauer

Alle gespeicherten Daten liegen in der Business-Central-Umgebung des Kunden. Das gespeicherte Ergebnis bleibt, bis der Eingehende Beleg gelöscht oder von einem Administrator zurückgesetzt wird. Eingehende Belege, Anhänge und Einkaufsrechnungen folgen den Regeln des Kunden; die App setzt dafür keine Löschfristen. Einträge des Aktivitätsprotokolls bleiben, bis ein Benutzer **Bereinigen** ausführt; die Aktion löscht Einträge, die älter als die eingestellte Aufbewahrungsdauer sind (Standard 30 Tage). Zur Speicherung beim Azure-Dienst siehe Ziffer 5, zur Telemetrie Ziffer 5, zu den Daten aus Support und Vertrieb Ziffer 6.

## 5. Weitergabe, Übermittlung an Dritte und Telemetrie

**An Ihre eigene Azure-Ressource.** Die wesentliche Übermittlung der App geht an die Azure-AI-Document-Intelligence-Ressource, die Sie in Ihrem eigenen Azure-Abonnement betreiben und als Endpunkt eintragen:

- **Gesendet** werden die Datei des Hauptanhangs des freigegebenen Eingehenden Belegs, vollständig und damit mit allen darauf enthaltenen Angaben (zum Beispiel Namen, Anschriften, Ansprechpartner, Steuernummern und Bankverbindungen), sowie die Modell-ID und die API-Version. Stammdaten sendet die App nicht.
- **Anmeldung:** Zuvor ruft FXI Core bei Microsoft Entra ID mit Ihrer App-Registrierung ein Zugriffstoken ab.
- **Zurück** kommt das Analyseergebnis, das die App in Ihrer Umgebung speichert.
- **Zeitpunkt:** nur für Belege, die ein Benutzer für die KI freigegeben hat. Erkannte strukturierte E-Rechnungen werden nicht gesendet; die Erkennung ist nicht garantiert. **Verbindung testen** sendet keine Rechnung.

Laut Microsoft wird die Rechnung in der Region Ihrer Ressource verarbeitet; Eingabedaten und Ergebnis werden dort verschlüsselt zwischengespeichert und 24 Stunden nach Abschluss der Analyse automatisch gelöscht und nicht für andere Zwecke verwendet ([Microsoft-Dokumentation](https://learn.microsoft.com/en-us/azure/ai-foundry/responsible-ai/document-intelligence/data-privacy-security), Stand 2026-12-30). Die App fordert keine frühere Löschung an. Für diesen Dienst gelten Ihre Verträge mit Microsoft, einschließlich Auftragsverarbeitung; fx-its ist daran nicht beteiligt. Die Wahl der Region und damit eines etwaigen Drittlandbezugs treffen Sie.

**An fx-its** übermittelt die App weder Rechnungsdateien noch ausgelesene Daten.

**Telemetrie.** Die Business-Central-Plattform sendet technische Telemetrie zu dieser Erweiterung (Fehler, Installations- und Aktualisierungsvorgänge sowie technische Ausführungsdaten einschließlich Mandanten- und Umgebungskennungen) an eine Application-Insights-Ressource von fx-its in der Azure-Region Germany West Central (Microsoft als Auftragsverarbeiter). Eigene Telemetrie-Ereignisse erzeugen FXI Incoming Invoice AI und FXI Core nicht. Rechnungsdateien und ausgelesene Rechnungsdaten sind nicht Teil der Telemetrie. Zweck: Fehleranalyse, Stabilität und Support. Aufbewahrung: 30 Tage, danach werden die Daten gelöscht.

## 6. Support, Vertriebskontakte und Dokumentationsseite

**Supportanfragen.** Wenn Sie an support@fx-its.de schreiben oder eine Anfrage im Ticketportal eröffnen, verarbeiten wir Ihren Namen, Ihre E-Mail-Adresse, Ihre Organisation, den Inhalt Ihrer Anfrage samt Anhängen und den Verlauf der Anfrage. Jede Support-E-Mail wird als Anfrage in unserem Ticketsystem Jira Service Management erfasst, das Atlassian (Atlassian Pty Ltd und Atlassian US, Inc.) als unser Auftragsverarbeiter betreibt. Unsere E-Mail wird von Microsoft 365 (Microsoft Ireland Operations Limited) als unserem Auftragsverarbeiter bereitgestellt. Zweck: Bearbeitung Ihrer Anfrage und Erbringung des vertraglich geschuldeten Supports.

**Anfragen über „Kontakt“.** Wenn Sie im AppSource-Eintrag von FXI Incoming Invoice AI die Kontaktschaltfläche („Contact me“) wählen, übermittelt uns Microsoft die dort eingegebenen Kontaktdaten über das Microsoft Partner Center (Herkunft der Daten, Art. 14 Abs. 2 Buchst. f DSGVO) — typischerweise Name, E-Mail-Adresse, Telefonnummer, Organisation, Land und Funktion. Zweck: Beantwortung Ihrer Anfrage und Zusendung eines Angebots. Angebote, Auftragsbestätigungen und Rechnungen verarbeiten wir in unserer Angebots- und Buchhaltungssoftware; deren Anbieter ist unser Auftragsverarbeiter.

**Dokumentationsseite.** Diese Seite wird auf GitHub Pages von GitHub, Inc. betrieben. Beim Aufruf verarbeitet GitHub Ihre IP-Adresse und technische Anfragedaten (Serverprotokoll), um die Seite auszuliefern und den Dienst zu schützen; fx-its hat keinen Zugriff auf diese Protokolle. Die Seite setzt keine eigenen Cookies und verwendet keine Analyse- oder Trackingdienste.

**Übermittlung in Drittländer.** Atlassian, Microsoft und GitHub können Daten in den USA und in anderen Ländern außerhalb der EU und des EWR verarbeiten. Atlassian, Microsoft und GitHub (als Tochtergesellschaft von Microsoft) sind nach dem EU-U.S. Data Privacy Framework zertifiziert, für das die Europäische Kommission einen Angemessenheitsbeschluss erlassen hat (Art. 45 DSGVO); ihre Auftragsverarbeitungsverträge enthalten außerdem die Standardvertragsklauseln der EU (Art. 46 Abs. 2 Buchst. c DSGVO), die auch Übermittlungen in Länder ohne Angemessenheitsbeschluss abdecken.

**Speicherdauer.**

- Anfragen, die nicht zu einem Vertrag führen: Löschung sechs Monate nach dem letzten Kontakt.
- Supportanfragen: Löschung drei Jahre nach Ende des Kalenderjahres, in dem die Anfrage geschlossen wurde (regelmäßige Verjährungsfrist, § 195 BGB), sofern sie nicht länger zur Geltendmachung oder Abwehr von Ansprüchen benötigt werden oder Handelsbriefe sind, die nach § 257 HGB aufzubewahren sind (zum Beispiel eine Mängelanzeige oder Kündigung); diese werden sechs Jahre aufbewahrt.
- Angebote, Auftragsbestätigungen, Rechnungen und andere Geschäftsbriefe: Aufbewahrung für die gesetzlichen Fristen nach § 257 HGB und § 147 AO (sechs Jahre für Geschäftsbriefe, acht Jahre für Buchungsbelege wie Rechnungen), danach Löschung.
- Serverprotokolle der Seite: Aufbewahrung durch GitHub nach dessen Regeln; fx-its speichert sie nicht.

**Bereitstellung der Daten und automatisierte Entscheidungen.** Sie sind nicht verpflichtet, personenbezogene Daten anzugeben. Ohne Ihre Kontaktdaten und den Inhalt Ihrer Anfrage können wir jedoch keine Anfrage beantworten, kein Angebot senden und keine Supportanfrage bearbeiten, und ohne die für den Vertrag nötigen Daten können wir ihn nicht schließen. fx-its trifft keine ausschließlich auf automatisierter Verarbeitung beruhenden Entscheidungen einschließlich Profiling (Art. 22 DSGVO).

## 7. Rechtsgrundlagen

- **Art. 6 Abs. 1 Buchst. b DSGVO** (Vertragserfüllung und vorvertragliche Maßnahmen auf Ihre Anfrage): Bearbeitung von Supportanfragen, Beantwortung von Anfragen über „Kontakt“, Angebote, Auftragsabwicklung und Kommunikation mit Ihnen zur Nutzung der Software.
- **Art. 6 Abs. 1 Buchst. c DSGVO** (rechtliche Verpflichtung): Aufbewahrung von Geschäftsbriefen und Buchhaltungsunterlagen nach § 257 HGB und § 147 AO.
- **Art. 6 Abs. 1 Buchst. f DSGVO** (berechtigte Interessen): Diagnose-Telemetrie — unser Interesse ist der stabile Betrieb der App, die Fehleranalyse und wirksamer Support; Supportanfragen von Personen, die nicht selbst unsere Vertragspartner sind (zum Beispiel Mitarbeitende eines Kunden) — unser Interesse ist die Bearbeitung der Anfrage des Kunden, für den sie handeln; Auslieferung und Sicherheit der Dokumentationsseite.

Kundendaten, die mit der Erweiterung verarbeitet werden, verarbeitet der Kunde als Verantwortlicher auf eigener Rechtsgrundlage.

## 8. Sicherheitsmaßnahmen

- Der Zugriff auf die Daten der App wird über Berechtigungssätze von Business Central gesteuert.
- Die Anmeldung am KI-Dienst erfolgt mit OAuth 2.0; das Client-Secret liegt im Isolated Storage.
- Die Speicherung von Anfrage- und Antwortinhalten im Protokoll ist standardmäßig ausgeschaltet.
- Der Quellcode ist in der ausgelieferten Symboldatei nicht einsehbar (`resourceExposurePolicy` ist eingeschränkt).

## 9. Rechte nach der DSGVO

Betroffene Personen, deren Daten mit der App verarbeitet werden, können ihre Rechte (Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit, Widerspruch) gegenüber dem Verantwortlichen ausüben, also der Organisation, die die Business-Central-Umgebung betreibt. fx-its kann solche Anfragen nicht selbst beantworten, sofern nicht als Auftragsverarbeiter beauftragt; fx-its leitet eingehende Anfragen nach Möglichkeit an den Kunden weiter.

Für Daten, die fx-its als Verantwortlicher verarbeitet (Ziffer 2), können Sie diese Rechte gegenüber fx-its über support@fx-its.de ausüben. Sie haben das Recht, der Verarbeitung auf Grundlage von Art. 6 Abs. 1 Buchst. f DSGVO aus Gründen, die sich aus Ihrer besonderen Situation ergeben, zu widersprechen.

## 10. Beschwerderecht

Sie haben das Recht, sich bei einer Datenschutzaufsichtsbehörde zu beschweren. Für fx-its zuständig ist: Landesbeauftragte für Datenschutz und Informationsfreiheit Nordrhein-Westfalen (LDI NRW), https://www.ldi.nrw.de.

## 11. Änderungen dieser Erklärung

fx-its kann diese Datenschutzerklärung aktualisieren. Die jeweils aktuelle Fassung steht unter <https://mfr-fx.github.io/FXN_IncomingInvoice-docs/legal/privacy-statement/>.

## 12. Kontakt

Fragen zu dieser Datenschutzerklärung:  
**fx-its** — support@fx-its.de
