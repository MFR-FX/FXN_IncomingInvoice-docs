# AppSource-Eintrag (Entwurf, Deutsch)

Entwurf zur Prüfung durch den Anbieter. Nicht Teil der Website. Angebotsart: "Contact me", kein Preis im Text.

## Name

**FXI Incoming Invoice AI** (muss zum App-Namen im Manifest passen)

## Suchzusammenfassung (max. 100 Zeichen)

Eingangsrechnungen mit Ihrer Azure-KI auslesen, prüfen und als Einkaufsrechnung anlegen

## Beschreibung

**Eingangsrechnungen direkt in Business Central auslesen**

FXI Incoming Invoice AI liest Lieferantenrechnungen am Eingehenden Beleg mit Azure AI Document Intelligence aus. Sie prüfen die erkannten Werte und erzeugen daraus eine ungebuchte Einkaufsrechnung. Die Ergebnisse sind Vorschläge; die App bucht nichts.

**Das leistet die App**

- Freigabe einzelner Eingehender Belege für die KI, Versand und Abruf im Hintergrund über die Aufgabenwarteschlange
- Prüfansicht mit Kreditor, Belegdaten, Beträgen, Zeilen und Konfidenzwerten
- Kreditorenzuordnung über USt-IdNr., IBAN oder Name
- Sachkontovorschlag je Zeile aus Text-Konto-Zuordnung, Kreditorenhistorie oder Vorgabekonto
- Prüfungen vor der Anlage: doppelte Rechnungsnummer, Beträge, Währung, Umsatzsteuer
- Abweichungen bei Beträgen nur nach ausdrücklicher, protokollierter Freigabe
- Wahlweise automatische Anlage ungebuchter Einkaufsrechnungen ab einem Konfidenzschwellenwert
- Hinweis bei auffälligem Belegdatum
- Erkannte E-Rechnungen (XRechnung, ZUGFeRD, Factur-X) werden nicht an den KI-Dienst gesendet
- Kacheln im Rollencenter Buchhalter

**Für wen:** Kreditorenbuchhaltung und Einkauf in Unternehmen, die Business Central online nutzen.

**Ihre Azure-Ressource, Ihre Daten:** Sie betreiben die Azure-AI-Document-Intelligence-Ressource selbst. Die Rechnungsdatei geht aus Ihrem Business Central an diese Ressource. fx-its erhält keine Rechnungsdaten.

**Preis:** auf Anfrage über "Contact me". Die Azure-Kosten rechnet Microsoft direkt mit Ihnen ab.

**Voraussetzungen:** Business Central online ab Version 27. Eine eigene Azure-AI-Document-Intelligence-Ressource mit App-Registrierung in Microsoft Entra ID. Die kostenlose App FXI Core von fx-its. Oberfläche in Englisch und Deutsch.

Dokumentation: https://mfr-fx.github.io/FXN_IncomingInvoice-docs/

## Kategorien (in Partner Center prüfen)

- Primär: Finance
- Sekundär: Operations

## Suchbegriffe (in Partner Center Anzahl prüfen)

- Eingangsrechnung
- Rechnungserkennung
- Document Intelligence
