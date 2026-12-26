---
category: general
date: 2026-12-20
description: Erstelle ein Rechteck in einem Word‑Dokument mit Java, gruppiere anschließend
  die Formen in Word, füge eine Linienform hinzu, setze die Füllfarbe und die Linienfarbe.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: de
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Rechteckform erstellen und Formen in Word mit Java gruppieren
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Create rectangle shape and group shapes in Word with Java
url: /de/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Rechteckform erstellen und Formen in Word mit Java gruppieren

Wenn Sie eine **Rechteckform** in einem Word-Dokument mit Java erstellen müssen, zeigt Ihnen diese Anleitung genau, wie das geht. Sie lernen außerdem, **Formen in Word zu gruppieren**, **Linienform hinzufügen**, **Füllfarbe festlegen** und **Linienfarbe festlegen** – alles in einem einzigen, ausführbaren Beispiel.

Die programmgesteuerte Arbeit mit Word fühlt sich oft an, als würde man viele kleine Objekte jonglieren. Dieses Tutorial nimmt das Rätselraten ab, indem es Sie Schritt für Schritt führt – von der Initialisierung des Dokuments bis zum Speichern der endgültigen Datei. Am Ende haben Sie eine `.docx`‑Datei, die ein Rechteck und eine Linie enthält, beide in einem `GroupShape` eingebettet.

## Voraussetzungen

* Java 17 (oder ein aktuelles JDK) installiert.
* Die Aspose.Words for Java‑Bibliothek zu Ihrem Projekt hinzugefügt (Maven‑Central‑Koordinaten: `com.aspose:aspose-words:23.12`).
* Grundlegende Kenntnisse der Java‑Syntax und objektorientierten Programmierung.

Es werden keine zusätzlichen Werkzeuge benötigt; der Code läuft auf jeder Plattform, die Java unterstützt.

## Schritt 1: Rechteckform mit DocumentBuilder erstellen

Die erste Aufgabe besteht darin, ein leeres Dokument zu erstellen und ein Rechteck einzufügen. Das Rechteck wird später Teil einer gruppierten Form werden.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Warum dieser Schritt wichtig ist:* `DocumentBuilder` bietet eine High‑Level‑API zum direkten Einfügen von Objekten in den Dokumentenfluss. Indem Sie zuerst ein `GroupShape` erstellen, stellen Sie sicher, dass sowohl das Rechteck als auch die Linie denselben Koordinatenraum teilen, wodurch spätere Positionierungen vorhersehbar werden.

## Schritt 2: Formen in Word mit einem GroupShape gruppieren

Ein `GroupShape` fungiert wie eine Leinwand, die mehrere untergeordnete Formen aufnehmen kann. Das Hinzufügen des Rechtecks zur Gruppe hält es organisiert und ermöglicht kollektive Transformationen (z. B. das gleichzeitige Verschieben beider Formen).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Tipp:* Passen Sie `setLeft` und `setTop` an, um das Rechteck genau an die gewünschte Stelle innerhalb der Gruppe zu positionieren.

## Schritt 3: Linienform zur Gruppe hinzufügen

Jetzt fügen wir eine Linie ein, die dasselbe Koordinatensystem wie das Rechteck verwendet. Dies demonstriert, wie man **Linienform hinzufügen** zu einer gruppierten Sammlung.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Warum das funktioniert:* Das visuelle Erscheinungsbild einer Linie wird durch ihre Breite und die `LineFormat`‑Eigenschaften definiert, nicht durch die Höhe. Durch das Setzen der Höhe auf `0` bleibt die Linie perfekt horizontal.

## Schritt 4: Füllfarbe für das Rechteck festlegen

Ein Rechteck ohne Füllung ist auf einer weißen Seite unsichtbar. Verwenden Sie **set fill color**, um es hervorzuheben.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Praktischer Hinweis:* `java.awt.Color` bietet eine große Auswahl vordefinierter Farben. Sie können auch benutzerdefinierte Farben mit `new Color(r, g, b)` erstellen.

## Schritt 5: Linienfarbe für die Linie festlegen

Ähnlich benötigt eine Linie eine Strichfarbe, um sichtbar zu sein. Dieser Schritt demonstriert **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tipp:* `LineFormat` steuert nicht nur die Farbe, sondern auch Strichstil, Stärke und Endkappen. Probieren Sie gern `setWeight`, `setDashStyle` usw. aus, um visuell reichhaltigere Darstellungen zu erzielen.

## Schritt 6: Dokument mit den gruppierten Formen speichern

Abschließend schreiben Sie das Dokument auf die Festplatte. Die resultierende Datei enthält das Rechteck und die Linie, beide innerhalb einer einzigen Gruppe.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Erwartetes Ergebnis:** Beim Öffnen von `GroupShapeDemo.docx` in Microsoft Word wird ein hellgraues Rechteck und eine blaue horizontale Linie angezeigt, beide als ein einzelnes gruppiertes Objekt auswählbar. Sie können sie zusammen verschieben, skalieren oder drehen, was ideal ist, um komplexe Diagramme programmgesteuert zu erstellen.

## Vollständiges, ausführbares Beispiel

Unten finden Sie das vollständige Programm ohne ausgelassene Teile. Kopieren Sie es in eine Datei `InsertGroupShapeDemo.java`, fügen Sie die Aspose.Words‑Abhängigkeit hinzu und führen Sie es aus.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Führen Sie das Programm aus mit:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Die erzeugte `GroupShapeDemo.docx` wird im aktuellen Verzeichnis abgelegt.

## Häufige Fragen und Sonderfälle

| Frage | Antwort |
|----------|--------|
| **Kann ich mehr als zwei Formen hinzufügen?** | Ja. Rufen Sie `group.appendChild(yourShape)` für jede zusätzliche Form auf. |
| **Was, wenn ich eine rotierte Gruppe benötige?** | Nachdem Sie die Gruppe erstellt haben, verwenden Sie `group.setRotationAngle(angleInDegrees)`, um die gesamte Sammlung zu drehen. |
| **Gibt es eine Begrenzung für die Gruppengröße?** | Die Gruppengröße wird durch die Abmessungen definiert, die Sie an `insertGroupShape(width, height)` übergeben. Erhöhen Sie diese Werte, wenn Ihre Formen über die aktuellen Grenzen hinausgehen. |
| **Wie ändere ich die Rahmenlinie des Rechtecks?** | Verwenden Sie `rectangle.getLineFormat().setColor(Color.BLACK)` und `rectangle.getLineFormat().setWeight(1.0)`, um Rahmenfarbe und -stärke festzulegen. |
| **Welche Version von Aspose.Words wird benötigt?** | Der Code funktioniert mit Aspose.Words for Java 23.12 und neuer; frühere Versionen können andere Methodensignaturen haben. |

## Fazit

Sie haben gelernt, wie man **Rechteckform** in einem Word-Dokument mit Java **erstellt**, **Formen in Word gruppiert**, **Linienform hinzufügt**, **Füllfarbe festlegt** und **Linienfarbe festlegt**. Dieses End‑zu‑Ende‑Beispiel bietet Ihnen eine solide Grundlage, um programmgesteuert umfangreichere Word‑Dokumente zu erstellen.

Als Nächstes sollten Sie folgende Themen erkunden:

* **Text auf Formen anwenden** (`Shape.setText`).
* **Verwendung von `ShapeType.OVAL` oder `ShapeType.PICTURE`** für mehr visuelle Vielfalt.
* **Export des Dokuments nach PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Fühlen Sie sich frei, mit verschiedenen Farben, Größen und Gruppentransformationen zu experimentieren, um Ihren eigenen Berichts‑ oder Diagrammerstellungsanforderungen gerecht zu werden. Viel Spaß beim Programmieren!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Rechteckform hinzufügen und Formen in Java gruppieren](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Wie man Ellipsen‑ und Rechteckformen in einer Gruppierung in einem Word‑Dokument mit Aspose.Words erstellt und einfügt](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Word‑Dokument mit Java erstellen – Form ausblenden und Füllfarbe festlegen](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}