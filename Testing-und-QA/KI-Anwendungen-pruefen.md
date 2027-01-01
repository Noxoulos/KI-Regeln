# KI-Anwendungen prüfen

Nutze diese Anleitung, wenn ein Arbeitsablauf Eingaben entgegennimmt, eine Modellantwort
verarbeitet und daraus ein sichtbares Ergebnis erzeugt. Wähle die relevanten Prüfungen
nach dem Risiko der Änderung. Ein neuer Agent oder ein externer Dienst ist dafür nicht nötig.

## 1. Vor dem Lauf entscheiden, was ein Fehler wäre

Beispiel für einen Assistenten, der aus einem Dokument eine Zusammenfassung erstellt.
Zwei unabhängig erzeugte Antworten dürfen verschieden formuliert sein. Beide müssen
die richtige Bestellung betreffen. Ein abgelehnter Upload darf keinen Modellauftrag auslösen.

| Nachweis | Testfall | Erwartung | Aussagegrenze |
|---|---|---|---|
| Schnittstelle | Bekannte Modellantwort mit Umlauten und Zeilenumbrüchen einspeisen | Die Ausgabe gehört zur aktuellen Anfrage und enthält den vollständigen Text | Sagt nichts über die Güte des Modells aus |
| Browser | Ergebnis öffnen, Sitzung unterbrechen, fortsetzen und exportieren | Inhalt und Zuordnung der gespeicherten Datei stimmen auch nach dem erneuten Öffnen | Gilt für den geprüften Browser und Speicherzustand |
| Modellqualität | Unbekannte Dokumente mit vorher festgehaltenen Fakten vorlegen | Anteil korrekter Pflichtangaben und erfundene Angaben getrennt berichten | Gilt für die geprüfte Stichprobe und Modellversion |
| Fehlerbehandlung | Modellaufruf nach erfolgreicher Anfrage unterbrechen | Keine alte Antwort als neuer Erfolg. Nach Wiederverbindung funktioniert eine neue Anfrage | Ein simulierter Ausfall belegt keine reale Netzstörung |

Für jede Zeile vorab Messgröße, zulässige Abweichung und Abbruchbedingung festlegen.
Wenn kein fachlich begründeter Grenzwert existiert, den Messwert als Beobachtung ausweisen.

## 2. Browserablauf mit Playwright prüfen

1. Lokales Testziel, isolierten Speicher und künstliche Daten festlegen. Externe Verbindungen
   und Benachrichtigungen ausschließen. Jede Testperson erhält den vorgesehenen Speicherzustand.
2. Anhand der sichtbaren Beschriftung zur Aktion navigieren. Auf den erwarteten Zustand warten.
   Einen Download bereits vor dem auslösenden Klick beobachten.
3. Das Ergebnis mit dem echten Leser der Anwendung prüfen. Eine Erfolgsmeldung allein
   erkennt weder eine leere Datei noch eine Verwechslung zwischen zwei Aufträgen.
4. Eine unvollständige Eingabe und eine gültige Eingabe aus einem anderen Vorgang prüfen.
   Beide müssen die bisher gültige Ausgabe unverändert lassen.
5. Bei einem Fehler den ersten Versuch mit seiner Ursache erfassen. Wiederholungen getrennt
   zählen. Screenshots, Videos und Traces nur bei Bedarf mit synthetischen Daten erzeugen.

## 3. Modelländerungen vergleichbar machen

- Entwicklungsbeispiele und zurückgehaltene Fälle getrennt halten. Identische Inhalte unter
  verschiedenen Namen vor dem Aufteilen erkennen. Für ähnliche Inhalte die Herkunft prüfen.
- Eingaben, Modellrevision, Konfiguration, Anzahl der Versuche und Auswahlregel vorab fixieren.
  Beim Vergleich nur die untersuchte Größe variieren. Änderungen an mehreren Größen benennen.
- Für jeden Fall protokollieren, wie viele Versuche brauchbar waren. Abbrüche und fehlende
  Ergebnisse im Nenner behalten. Ein Erfolg aus drei Versuchen und drei Erfolge aus drei
  Versuchen liefern unterschiedliche Aussagen über Zuverlässigkeit.
- Für subjektive Merkmale Reihenfolge ausgleichen, Varianten verdecken und Gleichstand
  zulassen. Auswahl und endgültige Beurteilung an getrennten Beispielen durchführen.
- Berichte über Laufzeit, Speicherbedarf und Inhalt getrennt lesen. Ein schnellerer Lauf
  kann mehr fachliche Fehler enthalten. Eine manuelle Freigabe bleibt eine eigene Entscheidung.

## 4. Dateiannahme und Vertraulichkeit

Prüfe mit selbst erzeugten, harmlosen Dateien in einer temporären Umgebung.

| Eingabe | Beobachtung |
|---|---|
| Zulässige Datei an der Größenobergrenze und knapp darüber | Wo wird begrenzt? Welcher nachgelagerte Dienst wurde noch aufgerufen? |
| Leere Datei oder Inhalt, der nicht zum deklarierten Typ passt | Prüft die zuständige Komponente den Inhalt und meldet sie den Fehler verständlich? |
| Zwei gleichnamige Dateien mit verschiedenem Inhalt | Bleiben beide Vorgänge getrennt und vorhandene Ergebnisse erhalten? |
| Abbruch während der Verarbeitung | Sind unfertige Ergebnisse unsichtbar und lässt sich der Vorgang fortsetzen? |
| Synthetischer Marker im Dateinamen und im Inhalt | Fehlt der Marker in öffentlichen Fehlern, Protokollen und automatisch hochgeladenen Artefakten? |

Einen Test der Anwendungsschicht und einen Test des vorgeschalteten Servers getrennt
ausweisen. Eine verkleinerte Testgrenze prüft das Verhalten an der Grenze. Den tatsächlichen
Ressourcenverbrauch bei großen Dateien muss man gesondert messen.

## 5. Nachweis zur Übergabe

Pro Fall genügen ein Bezeichner, der geprüfte Stand, Umgebung und Ersatzkomponenten,
Erwartung, Beobachtung, Zahl der Versuche, Ergebnis und offene Nachweise. Beispiel:

> Export nach Unterbrechung · lokaler Browser, simuliertes Modell · zwei gültige
> Downloads aus zwei Läufen · erneuter Import korrekt · Prüfung mit echtem Modell offen.

[Zur Teststrategie](../Workflows/Teststrategie-und-QA.md) · [Quellen und Einordnung](Quellen-und-Inspirationen.md)
