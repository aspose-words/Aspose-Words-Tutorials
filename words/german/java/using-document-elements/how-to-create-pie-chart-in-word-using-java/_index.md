---
category: general
date: 2026-12-20
description: How to create pie chart in Word using Java. Follow this step‑by‑step
  guide to insert and format a pie chart with Aspose.Words, including slice explosion.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: de
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Erstellen Sie ein Kreisdiagramm in Word mit Java – Schritt‑für‑Schritt‑Anleitung
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Wie man ein Kreisdiagramm in Word mit Java erstellt
url: /de/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ein Kreisdiagramm in Word mit Java erstellt

Ein Kreisdiagramm in Word mit Java zu erstellen ist eine häufige Anforderung, wenn Sie Berichte oder Dashboards programmgesteuert erzeugen. In diesem Tutorial lernen Sie, wie Sie ein Kreisdiagramm in ein Word‑Dokument mit **Aspose.Words for Java** einfügen, formatieren und einen Abschnitt durch Festlegen seiner Explosionsdistanz hervorheben.

Am Ende erhalten Sie eine `.docx`‑Datei, die ein vollständig gestaltetes Kreisdiagramm enthält und bereit ist, in Microsoft Word oder einem kompatiblen Viewer geöffnet zu werden. Nach dem Ausführen des Codes ist keine manuelle Bearbeitung erforderlich. Die Anleitung geht davon aus, dass Sie grundlegende Java‑Kenntnisse besitzen und eine aktuelle Version von Aspose.Words (24.10 oder neuer) installiert haben.

## Was Sie benötigen

* Java 17 (oder ein unterstütztes JDK)
* Aspose.Words for Java 24.10+ – die Methode `setExplosion` wurde in diesem Release hinzugefügt
* Eine IDE oder ein Build‑Tool (Maven/Gradle) zur Verwaltung des Aspose.Words‑JARs
* Schreibberechtigung für das Ausgabeverzeichnis, in dem die Word‑Datei gespeichert wird

## Schritt 1: Aspose.Words für Java einrichten

Fügen Sie die Aspose.Words‑Abhängigkeit zu Ihrem Projekt hinzu. Wenn Sie Maven verwenden, fügen Sie das folgende Snippet in `pom.xml` ein:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Für Gradle fügen Sie hinzu:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Nachdem die Bibliothek im Klassenpfad ist, können Sie die erforderlichen Klassen importieren:

```java
import com.aspose.words.*;
```

> **Profi‑Tipp:** Halten Sie das Aspose.Words‑JAR zur Laufzeit in Ihrem Klassenpfad; andernfalls werden die Klassen `DocumentBuilder` und `Chart` nicht gefunden.

## Schritt 2: Ein leeres Word‑Dokument erstellen

Ein `Document`‑Objekt repräsentiert das gesamte `.docx`‑Paket. Wenn Sie mit einem leeren Dokument beginnen, haben Sie die volle Kontrolle über den Inhalt, den Sie hinzufügen.

```java
// Create a new blank document
Document document = new Document();
```

Der `Document`‑Konstruktor erstellt eine In‑Memory‑Repräsentation einer Word‑Datei. Zu diesem Zeitpunkt findet kein Datei‑I/O statt, sodass der Vorgang schnell und sicher ist.

## Schritt 3: Einen DocumentBuilder zum Hinzufügen von Inhalt erhalten

`DocumentBuilder` ist die primäre API zum Einfügen von Text, Tabellen und Diagrammen. Sie funktioniert wie ein Cursor, der durch das Dokument wandert.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Der Builder ist automatisch am Anfang des ersten Abschnitts positioniert und bereit für den nächsten Einfügebefehl.

## Schritt 4: Ein Kreisdiagramm mit einer bestimmten Größe einfügen

Aspose.Words stellt die Methode `insertChart` bereit, die ein Diagramm des gewünschten `ChartType` erstellt. Die Methode gibt ein `Chart`‑Objekt zurück, das Sie weiter anpassen können.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Warum diese Größe?* Eine Breite von 400 pt (~5,5 in) und eine Höhe von 300 pt (~4,2 in) erzeugen ein Diagramm, das bequem auf eine Standard‑A4‑ oder Letter‑Seite passt, ohne dass zusätzliche Skalierung erforderlich ist.

## Schritt 5: Einen Abschnitt durch Festlegen seiner Explosionsdistanz hervorheben

Die Eigenschaft `Explosion` zieht einen Abschnitt vom Mittelpunkt des Kreises weg und lenkt das Auge des Lesers auf dieses Segment. Diese Funktion wurde in Aspose.Words 24.10 eingeführt, stellen Sie also sicher, dass Sie diese Version oder neuer verwenden.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Wie es funktioniert:* `getSeries()` gibt eine Sammlung von Datenserien zurück; ein Kreisdiagramm hat normalerweise eine einzige Serie. `setExplosion(15)` verschiebt den Abschnitt um 15 pt nach außen und erzeugt eine visuelle Hervorhebung.

### Zusätzliche Formatierungsoptionen (optional)

Sie können das Diagramm weiter anpassen, indem Sie auf seine Objekte `ChartData` und `ChartTitle` zugreifen:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Diese Aufrufe sind für das grundlegende Szenario „Wie man ein Kreisdiagramm in Word erstellt“ nicht erforderlich, zeigen jedoch die Flexibilität der **Word‑Dokument‑Diagramm‑API**.

## Schritt 6: Das Dokument mit dem formatierten Kreisdiagramm speichern

Schließlich schreiben Sie das Dokument auf die Festplatte. Wählen Sie einen Ort, in den Ihr Java‑Prozess schreiben kann.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Wenn Sie `PieChart.docx` in Microsoft Word öffnen, sehen Sie ein Kreisdiagramm, bei dem der erste Abschnitt um 15 pt explodiert ist, sowie einen Titel und Datenbeschriftungen, falls Sie diese hinzugefügt haben.

## Ergebnis überprüfen

1. Öffnen Sie die erzeugte Datei in Word.  
2. Bestätigen Sie, dass das Diagramm die erwartete Größe hat (≈5,5 × 4,2 Zoll).  
3. Prüfen Sie, dass der erste Abschnitt deutlich vom Rest getrennt ist (Explosions‑Effekt).  
4. Wenn Sie einen Titel oder Datenbeschriftungen hinzugefügt haben, überprüfen Sie, ob sie korrekt angezeigt werden.

Falls das Diagramm fehlt oder der Abschnitt nicht explodiert ist, überprüfen Sie erneut, dass Sie Aspose.Words 24.10+ verwenden und dass der Aufruf `setExplosion` nach der Erstellung des Diagramms ausgeführt wird.

## Häufige Fallstricke und wie man sie vermeidet

| Problem | Warum es passiert | Lösung |
|---------|-------------------|--------|
| `NoSuchMethodError` for `setExplosion` | Verwendung einer älteren Aspose.Words‑Version | Auf 24.10 oder höher aktualisieren |
| Chart appears blank | Keine Datenreihe hinzugefügt oder Reihe ist leer | Füllen Sie die Reihe mit mindestens einem Datenpunkt, bevor Sie `setExplosion` aufrufen |
| File not found on save | Ausgabeverzeichnis existiert nicht oder es fehlt die Schreibberechtigung | Verzeichnis erstellen (`new File("output").mkdirs()`) oder einen beschreibbaren Pfad wählen |
| Chart size is too large for the page | Breite/Höhe überschreiten die Seitenränder | Reduzieren Sie die Abmessungen (z. B. 350 × 250 pt) oder passen Sie die Seitenränder an |

## Vollständiges, ausführbares Beispiel



## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man ein Kreisdiagramm‑Segment in Java explodiert – Aspose.Words Diagramm‑Tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Wie man ein Kreisdiagramm in Word erstellt und docx als PDF speichert](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Wie man ein Kreisdiagramm in ein Word‑Dokument mit Java einfügt](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}