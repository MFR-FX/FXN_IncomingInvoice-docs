---
title: "Einrichtungs- und Bedienhilfe — Incoming Invoice AI"
permalink: /help/setup-guide/
---

# FXI Incoming Invoice AI — Einrichtungs- und Bedienhilfe

[English version]({{ site.baseurl }}/en/help/setup-guide/)

**Anbieter:** fx-its (Marco Frerix)  
**Kontakt:** support@fx-its.de  
**Stand:** 2026-12-30  
**Gilt für:** FXI Incoming Invoice AI 1.0

Diese Hilfe führt von der Azure-Ressource bis zur ersten Einkaufsrechnung. Die Abschnitte 1 bis 4 richten sich an Administratoren, die Abschnitte 5 bis 8 an Anwender in der Kreditorenbuchhaltung. Programmierkenntnisse sind nicht nötig.

## Was die App tut

FXI Incoming Invoice AI liest Lieferantenrechnungen, die als Datei am **Eingehenden Beleg** hängen, mit dem Dienst Azure AI Document Intelligence aus, zeigt das Ergebnis zur Prüfung an und erzeugt daraus eine **ungebuchte Einkaufsrechnung**. Die App bucht nie. Die ausgelesenen Werte sind Vorschläge, die Sie prüfen.

1. Sie geben einen Eingehenden Beleg zur KI-Extraktion frei (Status **Bereit**).
2. Ein Aufgabenwarteschlangenposten sendet die Datei an Ihre Azure-Ressource (Status **Gesendet**).
3. Ein zweiter Posten holt das Ergebnis ab (Status **Antwort erhalten**).
4. Sie prüfen die erkannten Werte.
5. Sie erzeugen die Einkaufsrechnung (Status **Beleg erstellt**) oder, wenn Sie die automatische Erzeugung einschalten, erledigt das ein dritter Posten.

Die Analyse läuft asynchron. Die App fragt das Ergebnis in einem festen Intervall ab (Standard: alle 5 Minuten). Eine eingehende Verbindung zu Ihrem Business Central ist nicht nötig.

Strukturierte E-Rechnungen (XRechnung, ZUGFeRD, Factur-X), die die App erkennt, werden **nicht** an den KI-Dienst gesendet (Abschnitt [5.7](#e-rechnung)).

<a id="voraussetzungen"></a>
## 1. Voraussetzungen

| Voraussetzung | Detail |
|---|---|
| Business Central | Online (SaaS), Version 27.0 oder neuer |
| FXI Core | Kostenlose Bibliotheks-App von fx-its ab Version 1.0.0.7. Sie liefert Verbindung, Anmeldung, Geheimnisverwaltung und Aktivitätsprotokoll und ist als Abhängigkeit der App erforderlich |
| KI-Dienst | Eine Azure-AI-Document-Intelligence-Ressource, die Sie selbst betreiben (Abschnitte 2 und 3). Die Azure-Kosten rechnet Microsoft direkt mit Ihnen ab |
| Azure-Rechte | Zum Anlegen der Ressource und zum Zuweisen der Rolle brauchen Sie ausreichende Rechte in Azure (in der Regel Besitzer der Ressourcengruppe), für die App-Registrierung das Recht, Anwendungen in Microsoft Entra ID zu registrieren |
| Dateien | PDF, PNG, JPG/JPEG oder TIF/TIFF (Abschnitt [8](#grenzen)) |

### Berechtigungen

| Berechtigungssatz (deutsche Oberfläche) | Zuweisen an | Was er erlaubt |
|---|---|---|
| FXNA Inv. AI Benutzer | Anwender in der Kreditorenbuchhaltung | Belege freigeben, Ergebnisse ansehen, Einkaufsrechnungen erzeugen. Kein Recht, Ergebnisse zu löschen. Enthält FXI Core Benutzer |
| FXNA Inv. AI Administrator | Wer die App einrichtet und betreibt | Alles aus „Benutzer“, dazu Einrichtung und Zurücksetzen. Enthält FXI Core Administrator |
| FXI Core Integration | Benutzer, unter dem die Aufgabenwarteschlangenposten laufen, sofern er nicht Administrator ist | Die Verbindung zum Dienst nutzen, ohne Zugangsdaten sehen oder ändern zu können |

In der englischen Oberfläche heißen die Sätze der App „FXI Incoming Invoice AI - User“ und „FXI Incoming Invoice AI - Admin“.

Die Aufgabenwarteschlangenposten laufen unter dem Benutzer, der sie anlegt. **Aufgabenwarteschlangenposten erstellen** erfordert den Administratorsatz der App. Soll ein eigener technischer Benutzer die Posten ausführen, legt er sie selbst an und braucht dafür diesen Satz. Zum Erzeugen von Einkaufsrechnungen brauchen Benutzer außerdem die üblichen Business-Central-Rechte für Einkaufsbelege und Eingehende Belege. Diese vergibt die App nicht.

### Ausgehende Aufrufe erlauben

Business Central erlaubt Erweiterungen ausgehende Aufrufe erst, wenn ein Administrator sie zulässt. Öffnen Sie die **Erweiterungsverwaltung**, wählen Sie die Erweiterung, dann **Konfigurieren**, und schalten Sie **HttpClient-Anforderungen zulassen** ein. Die Aufrufe führt FXI Core aus. Schalten Sie die Einstellung für FXI Core und für FXI Incoming Invoice AI ein.

<a id="azure-ressource"></a>
## 2. Azure-Ressource anlegen

1. Suchen Sie im Azure-Portal nach **Document Intelligence** und wählen Sie **Erstellen**.
2. Wählen Sie Abonnement und Ressourcengruppe.
3. **Region:** Die Rechnung wird in der Region der Ressource verarbeitet und dort kurzzeitig gespeichert. Wir empfehlen **Germany West Central**. Prüfen Sie in der Microsoft-Dokumentation, ob das Modell `prebuilt-invoice` dort verfügbar ist, und wählen Sie sonst eine andere Region in der EU.
4. **Name:** Er wird Teil der Adresse Ihrer Ressource und muss weltweit eindeutig sein.
5. **Preisstufe:** Zum Ausprobieren genügt **Free (F0)**, für den Echtbetrieb nehmen Sie **Standard (S0)**.

| | Free (F0) | Standard (S0) |
|---|---|---|
| Dateigröße je Analyse | bis 4 MB | bis 500 MB |
| Seiten je Analyse | nur die ersten 2 | bis 2.000 |
| Analyseanfragen je Sekunde | 1 | 15 (Standardwert) |

Werte laut Microsoft-Dokumentation zu den Dienstgrenzen von Document Intelligence, Stand 2026-12-30. Microsoft kann sie ändern. Abgerechnet wird nach Microsofts Preisen direkt an Sie.

Öffnen Sie nach der Bereitstellung **Schlüssel und Endpunkt** und notieren Sie den **Endpunkt**, in der Form `https://<ressourcenname>.cognitiveservices.azure.com/`. Den Schlüssel brauchen Sie nicht.

> **Netzwerk:** Die Aufrufe kommen aus dem Business-Central-Dienst von Microsoft, nicht aus Ihrem Firmennetz. Beschränken Sie die Ressource nicht auf Ihre IP-Adressen oder auf private Endpunkte.

<a id="authentifizierung"></a>
## 3. Anmeldung einrichten (Microsoft Entra ID)

Die App unterstützt ausschließlich **OAuth 2.0 Client Credentials** mit einer App-Registrierung in Ihrem Microsoft-Entra-ID-Verzeichnis. Die Anmeldung mit dem Ressourcenschlüssel des Dienstes wird nicht unterstützt.

> Die Anmeldung über Entra ID funktioniert nur mit dem Endpunkt in der Subdomain-Form `https://<ressourcenname>.cognitiveservices.azure.com/`, nicht mit regionalen Endpunkten (`https://<region>.api.cognitive.microsoft.com/`).

### 3.1 App-Registrierung anlegen

1. Öffnen Sie im Azure-Portal **Microsoft Entra ID** > **App-Registrierungen** > **Neue Registrierung**.
2. Vergeben Sie einen Namen, zum Beispiel `Business Central Incoming Invoice AI`, und wählen Sie **Nur Konten in diesem Organisationsverzeichnis**. Eine Umleitungs-URI ist nicht nötig.
3. Notieren Sie **Anwendungs-ID (Client)** und **Verzeichnis-ID (Mandant)**.
4. Unter **Zertifikate & Geheimnisse** legen Sie einen **neuen geheimen Clientschlüssel** an und kopieren sofort den **Wert** (nicht die Geheimnis-ID). Er wird nur einmal angezeigt.
5. Notieren Sie das Ablaufdatum. Ein abgelaufenes Geheimnis verhindert die Anmeldung.
6. API-Berechtigungen sind nicht nötig. Der Zugriff entsteht durch die Rollenzuweisung an der Ressource.

### 3.2 Rolle auf der Ressource zuweisen

1. Öffnen Sie die Document-Intelligence-Ressource > **Zugriffssteuerung (IAM)** > **Hinzufügen** > **Rollenzuweisung hinzufügen**.
2. Wählen Sie die Rolle **Cognitive Services User** und als Mitglied die App-Registrierung (Dienstprinzipal).
3. Speichern Sie. Die Zuweisung wirkt manchmal erst nach einigen Minuten.

### 3.3 Werte für Business Central

| Wert | Woher |
|---|---|
| Endpunkt-URL | Ressource, Schlüssel und Endpunkt |
| Client-ID | App-Registrierung, Anwendungs-ID |
| Client-Secret | App-Registrierung, Wert des Geheimnisses |
| Token-URL | `https://login.microsoftonline.com/<Verzeichnis-ID>/oauth2/v2.0/token` |
| Scope | `https://cognitiveservices.azure.com/.default` |

<a id="einrichtung"></a>
## 4. In Business Central einrichten

Suchen Sie nach **Incoming Invoice AI Einrichtung**. Sie finden die Seite auch in der **Manuellen Einrichtung** unter der Kategorie Einkauf (**Incoming Invoice AI einrichten**).

<a id="endpunkt"></a>
### 4.1 Endpunkt anlegen

Der Endpunkt beschreibt, wohin die App sendet und wie sie sich anmeldet. Legen Sie ihn im Bereich **Endpunkte** der Einrichtungsseite an.

| Feld | Wert |
|---|---|
| Code | frei wählbar, zum Beispiel `INVOICE-AI` |
| Beschreibung | zum Beispiel `Azure Document Intelligence` |
| Endpunkt-URL | der Endpunkt aus Abschnitt 2, ohne Pfad, beginnend mit `https://` |
| Transportart | HTTP |
| HTTP-Timeout (ms) | 30000 |
| Authentifizierungsart | OAuth 2.0 |
| OAuth-Gewährungsart | Client Credentials |
| Client-ID | die Anwendungs-ID |
| Token-URL | siehe 3.3 |

Danach in dieser Reihenfolge:

1. **Client-Secret festlegen:** Tragen Sie den Wert des Geheimnisses ein. FXI Core legt ihn im geschützten Speicher von Business Central (Isolated Storage) ab, nicht in einer Tabelle.
2. **Token-Anforderungstext bearbeiten:** Tragen Sie ein:

```
{% raw %}grant_type=client_credentials&client_id={{client_id}}&client_secret={{client_secret}}&scope=https%3A%2F%2Fcognitiveservices.azure.com%2F.default{% endraw %}
```

Die Werte in doppelten geschweiften Klammern sind Platzhalter, die FXI Core beim Abruf ersetzt. Schreiben Sie das Secret nicht in den Text.

**Prüfen Sie nach jeder Änderung am Endpunkt selbst, ob Endpunkt-URL und Token-URL stimmen.** Änderungen auf der Endpunktseite gelten als bestätigt, die Zugangsdaten gehen ab dann an das neue Ziel. Wechseln Sie die Authentifizierungsart, löscht FXI Core das Client-Secret. Die Aktion **Ziel bestätigen** brauchen Sie nur, wenn FXI Core das Senden verweigert, weil das Ziel außerhalb dieser Seite geändert wurde, zum Beispiel durch ein Konfigurationspaket.

Testen Sie die Verbindung mit der Aktion oben auf der Einrichtungsseite der App (4.3), nicht mit der gleichnamigen Aktion im Bereich Endpunkte.

<a id="einrichtungsfelder"></a>
### 4.2 Felder der Einrichtungsseite

| Feld | Bedeutung | Standard |
|---|---|---|
| **Aktiviert** | Hauptschalter. Schalten Sie ihn erst ein, wenn der Endpunkt eingerichtet ist | aus |
| **Endpunktcode** | Der Endpunkt aus 4.1. Zur Auswahl stehen nur Endpunkte mit OAuth 2.0 | leer |
| **Modell-ID** | Auswertungsmodell des Dienstes. Nicht ändern: die Übernahme der Werte ist auf `prebuilt-invoice` zugeschnitten | `prebuilt-invoice` |
| **API-Version** | Version der Dienstschnittstelle | `2024-11-30` |
| **Abrufintervall (Min.)** | Abstand der Läufe in der Aufgabenwarteschlange. Nach einer Änderung **Aufgabenwarteschlangenposten erstellen** ausführen | 5 |
| **Zeitlimit für Ergebnis (Stunden)** | Nach so vielen Stunden ohne Ergebnis wechselt der Beleg auf Fehler. Azure bewahrt Ergebnisse 24 Stunden nach Abschluss auf, ein höherer Wert hilft nicht | 24 |
| **E-Rechnungen überspringen** | Erkannte strukturierte E-Rechnungen werden nicht an den KI-Dienst gesendet (5.7) | an |
| **Vorgabe-Sachkontonr.** | Konto für Zeilen, für die weder die Text-Konto-Zuordnung noch die Kreditorenhistorie ein Konto liefert. Es muss ein nicht gesperrtes Buchungskonto mit Direktbuchung sein | leer |
| **Konfidenzschwellenwert** | Schwelle in Prozent für die automatische Erzeugung, gilt für das Ergebnis und für jede Zeile. 0 wirkt wie 80 | 80 |
| **Betragstoleranz** | Erlaubte Abweichung bei den Betragsprüfungen in Belegwährung, gedacht für Rundungsdifferenzen. 0 wirkt wie 0,05. Bei Werten über 1 warnt die Seite | 0,05 |
| **Rechnung automatisch erstellen** | Einkaufsrechnungen automatisch erzeugen (5.5) | aus |
| **Historientiefe** | Anzahl der letzten gebuchten Einkaufsrechnungszeilen des Kreditors, aus denen das Sachkonto bestimmt wird | 20 |
| **Dimensionen aus Historie** | Übernimmt für Dimensionen ohne Standardwert die Dimensionen aus der Historienzeile | aus |

Zugangsdaten stehen nicht auf dieser Seite, sie gehören zum Endpunkt.

<a id="verbindung-testen"></a>
### 4.3 Verbindung testen

Wählen Sie den Endpunktcode und dann die Aktion **Verbindung testen**. Der Test sendet keine Rechnung. Er ruft die Informationsseite des Dienstes mit den gespeicherten Zugangsdaten auf und funktioniert auch, wenn die App noch nicht aktiviert ist. Er erfordert den Administratorsatz der App. Die Meldung unterscheidet:

| Ergebnis | Bedeutung |
|---|---|
| Der Dienst hat geantwortet und die Anfrage angenommen (Status 200) | Adresse und Anmeldung sind in Ordnung |
| Keine Antwort | Adresse, Netzwerkbeschränkung der Ressource und Erlaubnis für ausgehende Aufrufe prüfen |
| Status 401 oder 403 | Anmeldung abgelehnt: Zugangsdaten und Rollenzuweisung prüfen |
| Status 400 oder 404 | Endpunkt-URL oder API-Version prüfen |
| Status 408, 429 oder ab 500 | Problem beim Dienst, später erneut testen |
| Anderer Status | Adresse erreichbar, Zugangsdaten aber nicht bestätigt |
| „Das OAuth-Token konnte nicht angefordert werden“ | Client-Secret, Client-ID, Token-URL, Token-Anforderungstext und Erlaubnis für ausgehende Aufrufe prüfen |

<a id="job-queue"></a>
### 4.4 Aufgabenwarteschlangenposten anlegen

Aktivieren Sie die App und wählen Sie **Aufgabenwarteschlangenposten erstellen**. Die App legt wiederkehrende Posten an:

| Posten | Aufgabe |
|---|---|
| FXI Incoming Invoice AI - Senden | Sendet freigegebene Belege |
| FXI Incoming Invoice AI - Ergebnisse abrufen | Holt Ergebnisse gesendeter Belege ab |
| FXI Incoming Invoice AI - Einkaufsrechnungen erstellen | Erzeugt Rechnungen, nur wenn **Rechnung automatisch erstellen** an ist |

Die Posten laufen unter Ihrem Benutzer. Prüfen Sie auf der Seite **Aufgabenwarteschlangenposten**, ob sie bereit sind. Nach einer Änderung des Abrufintervalls führen Sie die Aktion erneut aus.

<a id="aktivitaetsprotokoll"></a>
### 4.5 Aktivitätsprotokoll

Die Aufrufe an den Dienst stehen im **Aktivitätsprotokoll** von FXI Core, erreichbar über die Einrichtungsseite, mit Zeitpunkt, Benutzer, Methode, HTTP-Status, Dauer, Fehlertext und Referenz (Belegnummer oder Anforderungs-ID). Der Herkunftscode ist `FXNA-INVAI`.

Die Rechnung steht standardmäßig **nicht** im Protokoll, solange in der FXI-Core-Einrichtung **Nutzdaten speichern** aus ist. Lassen Sie die Einstellung im Echtbetrieb aus. Alte Einträge entfernen Sie mit **Bereinigen**; das geschieht nicht automatisch.

<a id="alltag"></a>
## 5. Im Alltag

### 5.1 Beleg zur KI-Extraktion freigeben

1. Erfassen Sie die Rechnung als **Eingehenden Beleg**. Die Datei muss als **Hauptanhang** am Beleg hängen.
2. Wählen Sie auf der Belegkarte oder in der Liste **Für KI freigeben**.
3. Der Beleg wechselt auf **Bereit** und wird beim nächsten Lauf gesendet.

Freigeben lässt sich ein Beleg im Status **Nicht verarbeitet** oder **Fehler**. Bei erneuter Freigabe aus **Fehler** beginnt eine neue Analyse.

Die Felder stehen auf der Belegkarte im Bereich **KI-Extraktion**: KI-Status, KI-Anforderungs-ID, Zeitstempel und KI-Fehlermeldung.

### 5.2 Status verfolgen

In der Liste der Eingehenden Belege sehen Sie **KI-Status**, **An KI gesendet am** und **KI-Fehlermeldung**. Im Rollencenter **Buchhalter** zeigt der Bereich **KI-Eingangsrechnungen** die Kacheln **Bereit für KI**, **An KI gesendet**, **Antwort erhalten**, **Zu prüfen** und **KI-Fehler**. Ein Klick öffnet die zugehörigen Belege.

<a id="extraktion"></a>
### 5.3 Extraktion prüfen

Sobald ein Ergebnis vorliegt, öffnen Sie es mit **Extraktion anzeigen**. Die Seite **Eingangsrechnungsextraktion** zeigt Kreditor (Name, USt-IdNr., IBAN wie gelesen), Belegangaben (Rechnungsnummer, Belegdatum, Fälligkeit, Bestellnummer), Währung und Beträge, Zeilen und die Konfidenzwerte des Dienstes. Werte unter dem Konfidenzschwellenwert sind markiert. Mit **Eingehenden Beleg öffnen** gelangen Sie zurück zur Datei.

Die Werte sind so, wie der Dienst sie gelesen hat, und können falsch sein. Vergleichen Sie vor allem Kreditor, Rechnungsnummer, Datum und Beträge mit der Rechnung. Von Hand ändern lässt sich auf dieser Seite nur die **zugeordnete Kreditorennummer**.

**Warnung zum Belegdatum:** Liegt das Belegdatum mehr als einen Monat nach oder mehr als ein Jahr vor dem Arbeitsdatum, zeigt die Seite den Hinweis „Belegdatum prüfen: Es liegt weit vom Arbeitsdatum entfernt und wurde möglicherweise falsch gelesen.“ Die manuelle Erzeugung bleibt möglich; automatisch wird für solche Belege keine Rechnung erstellt.

Ein neuer Lauf überschreibt das Ergebnis; je Beleg gibt es ein Ergebnis.

<a id="einkaufsrechnung"></a>
### 5.4 Einkaufsrechnung erzeugen

Wählen Sie in der Extraktion **Einkaufsrechnung erstellen**. Die App prüft unter anderem:

- **Kreditor:** Zuordnung über USt-IdNr., dann IBAN, dann Name, jeweils nur bei genau einem Treffer; gesperrte Kreditoren zählen nicht. Eine von Ihnen eingetragene Kreditorennummer hat Vorrang.
- **Rechnungsnummer:** muss gelesen sein und darf beim Kreditor noch nicht vorkommen (offen oder gebucht).
- **Beträge:** Netto plus Umsatzsteuer muss innerhalb der Betragstoleranz dem Brutto entsprechen.
- **Währung:** muss in Business Central angelegt sein.
- **Umsatzsteuer:** Business Central berechnet sie aus den Buchungsgruppen. Weicht sie über die Toleranz hinaus ab, wird keine Rechnung angelegt; gelesene und berechnete Beträge stehen in der Extraktion. Wurde keine Umsatzsteuer gelesen und stimmt das Brutto, legt die App bei manueller Erzeugung die Rechnung an und setzt das Ergebnis der MwSt.-Prüfung auf **MwSt. fehlt**. Prüfen Sie dann die Umsatzsteuer vor dem Buchen.

Besteht die Rechnung die Prüfungen, entsteht eine **ungebuchte Einkaufsrechnung** mit je einer Sachkontozeile je erkannter Zeile und der Verknüpfung zum Eingehenden Beleg. Ergeben Menge und Preis nicht den Zeilenbetrag (zum Beispiel bei Zeilenrabatt), übernimmt die App Menge 1 mit dem Zeilenbetrag und hängt die gelesene Menge und den Preis an die Beschreibung an. Die App leitet nichts aus dem Steuersatz der Rechnung ab.

**Sachkonto je Zeile,** die erste Stufe mit Treffer gewinnt:

1. **Text-Konto-Zuordnung** von Business Central; kreditorenspezifische Zuordnungen gehen vor.
2. **Kreditorenhistorie:** das häufigste Sachkonto in den letzten gebuchten Einkaufsrechnungszeilen dieses Kreditors (Historientiefe).
3. **Vorgabe-Sachkontonr.**

In der Einkaufsrechnung zeigt die Spalte **KI-Kontoquelle** die Herkunft (Zuordnung, Historie, Vorgabekonto). Prüfen Sie Zeilen mit Vorgabekonto besonders genau.

Die Verantwortung für Inhalt, Kontierung, Vorsteuerabzug und Buchung bleibt bei Ihnen.

#### Belege, die zu prüfen sind

Hält eine Prüfung die Erzeugung an, bleibt der Beleg auf **Antwort erhalten**. Die Liste **Eingangsrechnungsextraktionen** hat die Ansichten **Zu prüfen** und **Ohne Rechnung**.

Bei Betragsabweichungen (Betragsprüfung, MwSt.-Prüfung, MwSt. nicht gelesen), die berechtigt sind, wählen Sie **Trotz Abweichung erstellen**. Die App zeigt gelesene und berechnete Beträge und fragt nach. Benutzer, Zeitpunkt, Abweichung und Beträge werden unter **Freigegebene Abweichung** festgehalten. Andere Gründe, etwa eine doppelte Rechnungsnummer, lassen sich nicht freigeben.

Hat der Dienst Rechnungsnummer oder Währung falsch oder gar nicht gelesen, legen Sie die Rechnung aus dem Eingehenden Beleg mit den Standardfunktionen von Business Central an und tragen Sie die Kreditorenrechnungsnummer sofort ein.

### 5.5 Automatische Erzeugung

Ist **Rechnung automatisch erstellen** an, erzeugt die Aufgabenwarteschlange Rechnungen für Belege mit Antwort, deren Konfidenz insgesamt und in jeder Zeile mindestens dem Schwellenwert entspricht. Es gelten dieselben Prüfungen; andere Belege stehen unter **Zu prüfen**. Gebucht wird nichts. Beginnen Sie mit der manuellen Erzeugung und schalten Sie die Automatik erst ein, wenn die Ergebnisse für Ihre Kreditoren verlässlich sind.

Löschen Sie eine erzeugte, ungebuchte Rechnung, geht der Beleg zurück auf **Antwort erhalten** mit dem Grund „Einkaufsrechnung gelöscht“. Der Job legt sie nicht erneut an; manuell ist das möglich. Belege, die die Betrags- oder MwSt.-Prüfung angehalten hat, geben Sie nach der Korrektur in der Liste **Eingangsrechnungsextraktionen** mit **Für automatische Erstellung freigeben** wieder frei. Belege mit anderen Gründen, etwa fehlendem Kreditor, versucht der Job nach der Korrektur von selbst erneut. Ausgenommen sind gelöschte Rechnungen, zu niedrige Konfidenz und unplausibles Belegdatum.

### 5.6 Neu analysieren oder zurücksetzen

- **Erneut analysieren:** Belege im Status **Fehler** erneut freigeben (nicht bei E-Rechnungen).
- **KI zurücksetzen:** setzt den Beleg auf **Nicht verarbeitet** und löscht Anforderungs-ID, Zeitstempel, Fehlermeldung und Ergebnis. Nur für Administratoren, nach Rückfrage. Gesperrt, wenn der Beleg gebucht ist oder eine Einkaufsrechnung zu ihm existiert.
- **Beleg löschen:** Mit dem Eingehenden Beleg wird auch sein gespeichertes Ergebnis gelöscht, einschließlich des Nachweises einer freigegebenen Abweichung.

<a id="e-rechnung"></a>
### 5.7 XRechnung und ZUGFeRD

Vor dem Versand prüft die App alle Anhänge des Belegs:

| Fall | Erkennung |
|---|---|
| Strukturierte XML-Rechnung | XML im Format UBL (Rechnung oder Gutschrift) oder CII |
| ZUGFeRD oder Factur-X | PDF mit eingebetteter Datei `factur-x.xml`, `zugferd-invoice.xml` oder `xrechnung.xml` |

Eine erkannte E-Rechnung wird **nicht** an den KI-Dienst gesendet. Der Beleg wechselt auf **Fehler** mit dem Hinweis „Structured e-invoice“. Das ist kein Defekt: Erfassen Sie die Rechnung mit dem E-Beleg-Import von Business Central. Geben Sie den Beleg nicht erneut frei, er wird sonst wieder angehalten.

Die Erkennung ist nicht garantiert. Lässt sich eine Datei nicht prüfen oder ist ein Anhang größer als 25 MB, nimmt der Beleg den normalen Weg über den KI-Dienst. Mit **E-Rechnungen überspringen** (4.2) steuern Sie die Prüfung.

<a id="status"></a>
## 6. Statusmodell

| KI-Status | Bedeutung | Nächster Schritt |
|---|---|---|
| **Nicht verarbeitet** | Die App hat den Beleg nicht angefasst | **Für KI freigeben** |
| **Bereit** | Wartet auf den Versand | Lauf des Sende-Postens |
| **Gesendet** | Die Datei liegt beim Dienst | Lauf des Abruf-Postens |
| **Antwort erhalten** | Ergebnis liegt vor | Prüfen, Rechnung erzeugen |
| **Beleg erstellt** | Die Einkaufsrechnung ist angelegt, nicht gebucht | Prüfen und buchen |
| **Fehler** | Ein Schritt ist gescheitert, Grund in **KI-Fehlermeldung** | Ursache beheben, erneut freigeben |

Scheitert eine Prüfung beim Erzeugen der Rechnung, entsteht kein Fehlerstatus: Der Beleg bleibt auf **Antwort erhalten**.

<a id="fehlerbehebung"></a>
## 7. Fehlerbehebung

Die Meldung steht am Beleg in **KI-Fehlermeldung**. Details zu den Aufrufen zeigt das Aktivitätsprotokoll.

### Versand und Abruf

Kurze Störungen (keine Antwort, Status 408, 429 oder ab 500) versucht die App beim Versand selbst erneut: Der Beleg bleibt auf **Bereit** und wechselt erst nach fünf vergeblichen Versuchen auf **Fehler**. Beim Abruf bleibt er auf **Gesendet**, bis das Zeitlimit erreicht ist.

| Meldung | Maßnahme |
|---|---|
| Einrichtung fehlt oder ist ausgeschaltet, Endpunkt fehlt oder ungeeignet | Einrichtung vervollständigen (4.1, 4.2), Beleg erneut freigeben. Ist die App ausgeschaltet oder der Endpunkt unbrauchbar, wechseln auch gesendete Belege auf Fehler |
| Kein Hauptanhang, Hauptanhang ohne Inhalt | Datei als Hauptanhang hinzufügen |
| Nicht unterstützter Dateityp | Als PDF, PNG, JPG oder TIFF bereitstellen |
| Structured e-invoice | E-Beleg-Import verwenden (5.7) |
| Anmeldung am KI-Dienst fehlgeschlagen oder Dienst nicht verfügbar | Bei Wiederholung **Verbindung testen**; Client-Secret (Ablauf), Client-ID und Token-URL prüfen |
| Dienst nicht erreichbar | Endpunkt-URL, Netzwerkbeschränkung der Ressource und Erlaubnis für ausgehende Aufrufe prüfen |
| Authentifizierung fehlgeschlagen (HTTP 401/403) | Rolle **Cognitive Services User** auf genau dieser Ressource und Subdomain-Endpunkt prüfen |
| Endpunkt, Modell oder Ergebnis nicht gefunden (HTTP 404) | Endpunkt-URL, Modell-ID und API-Version prüfen |
| Anforderung vom Dienst abgelehnt (HTTP 400) | Datei prüfen (beschädigt, passwortgeschützt, unlesbar) |
| Beleg zu groß | Datei verkleinern oder Preisstufe S0 verwenden |
| Anforderungslimit erreicht, Dienstfehler | Später erneut freigeben, bei regelmäßigem Auftreten die Preisstufe prüfen |
| Das Ergebnis ist abgelaufen oder unbekannt | Erneut freigeben |
| Innerhalb von … Stunden wurde kein Ergebnis empfangen | Aufgabenwarteschlange prüfen, erneut freigeben |
| Analyse fehlgeschlagen, keine Rechnung im Ergebnis | Datei auf Lesbarkeit prüfen, erneut freigeben |
| Inkonsistenter Zustand | Beleg erneut freigeben |

### Erzeugen der Einkaufsrechnung

| Grund | Maßnahme |
|---|---|
| Kreditor nicht zugeordnet, Kreditor nicht eindeutig | Stammdaten prüfen oder die zugeordnete Kreditorennummer in der Extraktion eintragen |
| Kred.-Rechnungsnr. bereits vorhanden | Auf doppelte Erfassung prüfen |
| Kred.-Rechnungsnr. fehlt | Rechnung aus dem Eingehenden Beleg im Standard anlegen |
| Betragsprüfung fehlgeschlagen | Beträge vergleichen. In der Preisstufe F0 liest der Dienst nur die ersten zwei Seiten, bei längeren Rechnungen fehlen dann Zeilen oder Summen; gegebenenfalls **Trotz Abweichung erstellen** oder von Hand erfassen |
| MwSt.-Prüfung fehlgeschlagen | Zeilen, Sachkonto und MwSt.-Buchungsgruppen prüfen |
| MwSt. nicht gelesen | Umsatzsteuer prüfen und manuell erzeugen |
| Freigabe gilt nicht mehr | Werte haben sich geändert: erneut prüfen und freigeben |
| Unbekannte Währung | Währung anlegen |
| Vorgabe-Sachkonto fehlt | Konto in der Einrichtung eintragen |
| Konfidenz unter Schwellenwert | Prüfen und manuell erzeugen |
| Einkaufsrechnung gelöscht | Bei Bedarf manuell erzeugen |
| Nicht bereit für die Erstellung | Status des Belegs prüfen |
| Belegdatum unplausibel | Datum mit der Rechnung vergleichen und manuell erzeugen |
| Belegerstellung fehlgeschlagen | Häufige Ursachen: fehlender Wechselkurs oder fehlende MwSt.-Buchungsmatrix. Die App zeigt die Ursache nicht an; beim Anlegen der Rechnung im Standard erscheint die Meldung |

### Wenn nichts passiert

1. Ist **Aktiviert** gesetzt und der **Endpunktcode** gefüllt?
2. Laufen die Aufgabenwarteschlangenposten, und hat ihr Benutzer die nötigen Berechtigungen?
3. Was meldet **Verbindung testen**?
4. Was steht im Aktivitätsprotokoll?

<a id="grenzen"></a>
## 8. Grenzen

- Die App ist für **Eingangsrechnungen** gedacht und erzeugt ausschließlich Einkaufsrechnungen, keine Gutschriften.
- An den KI-Dienst geht nur der **Hauptanhang**.
- Dateitypen: PDF, PNG, JPG/JPEG, TIF/TIFF.
- Dateigröße und Seitenzahl begrenzen der Dienst und Ihre Preisstufe (Abschnitt 2). In der Stufe F0 werden Dateien über 4 MB abgelehnt und nur die ersten zwei Seiten gelesen. Setzen Sie für den Echtbetrieb S0 ein.
- Bilder müssen zwischen 50 x 50 und 10.000 x 10.000 Pixeln liegen, PDF-Dateien dürfen nicht passwortgeschützt sein.
- Eine Rechnung je Datei.
- Unterstützte Sprachen und Länder richten sich nach dem Modell `prebuilt-invoice` von Microsoft.
- Keine Artikelzuordnung: Die Zeilen werden als Sachkontozeilen angelegt.
- Die Gründe, aus denen keine Rechnung entstand, werden in der Sprache des auslösenden Benutzers gespeichert.
- Nur Business Central Online.
- **Ergebnisse sind Vorschläge.** Auch ein hoher Konfidenzwert garantiert keinen richtigen Wert. Nichts wird automatisch gebucht.

## Weitere Informationen

- [Datenschutzerklärung]({{ site.baseurl }}/legal/privacy-statement/)
- [Lizenzvereinbarung (EULA)]({{ site.baseurl }}/legal/eula/)
- [Support]({{ site.baseurl }}/support/) — bitte keine Rechnungen oder Rechnungsinhalte per E-Mail senden.
