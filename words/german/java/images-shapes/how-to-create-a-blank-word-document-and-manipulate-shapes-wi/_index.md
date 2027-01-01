---
category: general
date: 2026-12-31
description: Erfahren Sie, wie Sie ein leeres Word‑Dokument erstellen, Formen gruppieren
  und sie mit Java ausblenden. Dieser Leitfaden behandelt das Gruppieren und Ausblenden
  von Formen in Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: de
lastmod: 2026-12-31
og_description: Erstellen Sie ein leeres Word‑Dokument, gruppieren Sie Formen und
  blenden Sie sie mit Java aus. Folgen Sie diesem umfassenden Tutorial, um die Formenbearbeitung
  in Aspose.Words zu meistern.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Erstelle ein leeres Word‑Dokument und verwalte Formen in Java – Schritt‑für‑Schritt‑Anleitung
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Wie man ein leeres Word‑Dokument erstellt und Formen mit Java manipuliert
url: /de/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Wie man ein leeres Word-Dokument erstellt und Formen mit Java manipuliert

Wenn Sie ein **leeres Word-Dokument erstellen** müssen, das später benutzerdefinierte Grafiken enthält, zeigt Ihnen dieses Tutorial genau, wie es geht. Sie sehen, wie Sie mehrere Zeichenobjekte gruppieren, die gesamte Gruppe ausblenden und schließlich das Ergebnis als `.docx`‑Datei speichern – alles mit Java und Aspose.Words.

Zusätzlich zum Hauptziel behandeln wir **wie man Formen gruppiert** und **wie man Formen ausblendet**, sodass sie beim Öffnen des Dokuments nicht erscheinen. Am Ende dieser Anleitung haben Sie ein wiederverwendbares Code‑Snippet, das Sie in jedes Java‑Projekt einfügen können.

## Voraussetzungen

| Anforderung | Grund |
|-------------|--------|
| Java 17 oder höher | Die neuesten Sprachfeatures und bessere Leistung |
| Aspose.Words for Java 24.10 (oder neuer) | Stellt die APIs `Document`, `DocumentBuilder`, `GroupShape` und `Shape` bereit, die im Beispiel verwendet werden |
| Maven oder Gradle Build‑Tool | Vereinfacht das Hinzufügen der Aspose.Words‑Abhängigkeit |
| Eine IDE wie IntelliJ IDEA oder Eclipse | Für einfaches Kompilieren und Debuggen |

Fügen Sie die Aspose.Words‑Abhängigkeit zu Ihrer `pom.xml` hinzu, wenn Sie Maven verwenden:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Oder zu `build.gradle` für Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Schritt 1: Erstellen eines leeren Word-Dokuments

Der erste Schritt besteht darin, ein leeres `Document`‑Objekt zu instanziieren. Dieses Objekt repräsentiert die gesamte Word‑Datei und beginnt ohne Inhalt.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Warum das wichtig ist*: Ein leeres Dokument bietet Ihnen eine saubere Leinwand. Der `DocumentBuilder` vereinfacht das Einfügen von Formen, Absätzen und anderen Knoten, ohne dass Sie manuell durch den Dokumentbaum navigieren müssen.

## Schritt 2: Einfügen einer Gruppierungsform, um andere Zeichenobjekte zu halten

Eine **GroupShape** fungiert wie ein Container; jede Form, die Sie ihr hinzufügen, wird gemeinsam bewegt und formatiert. Dies ist das Kernstück von **wie man Formen gruppiert** in Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Warum das wichtig ist*: Das Gruppieren von Formen ist nützlich, wenn Sie mehrere Grafiken als eine Einheit behandeln müssen – z. B. ein Logo und dessen Beschriftung gemeinsam zu verschieben.

## Schritt 3: Hinzufügen einer Rechteckform innerhalb der Gruppe

Jetzt erstellen wir ein Rechteck, setzen seine Abmessungen und fügen es der zuvor erstellten Gruppe hinzu.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Warum das wichtig ist*: Durch das Anhängen des Rechtecks an die `GroupShape` erbt es die Sichtbarkeit und Positionierung der Gruppe. Sie können beliebig viele Formen hinzufügen – Linien, Bilder, Textfelder – mittels derselben `appendChild`‑Methode.

## Schritt 4: Die gesamte Gruppe ausblenden, damit sie beim Öffnen des Dokuments nicht sichtbar ist

Manchmal müssen Sie Metadaten oder Platzhaltergrafiken speichern, die bis zu einem späteren Schritt unsichtbar bleiben sollen. Das ist das Wesentliche von **wie man Formen ausblendet**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Warum das wichtig ist*: Das Setzen von `Hidden` auf `true` markiert die Gruppe als unsichtbar in der Word‑Benutzeroberfläche. Die Formdaten bleiben in der Datei erhalten, sodass Sie sie bei Bedarf später programmgesteuert wieder einblenden können.

## Schritt 5: Dokument auf dem Datenträger speichern

Abschließend speichern Sie das Dokument an einem Ort Ihrer Wahl. Die Datei wird die versteckte Gruppierungsform enthalten.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Warum das wichtig ist*: Das Speichern finalisiert alle Änderungen. Der Ordner `output` sollte existieren oder Sie können ihn programmgesteuert mit `new File("output").mkdirs();` erstellen.

## Vollständiges, ausführbares Beispiel

Wenn wir alles zusammenfügen, erhalten Sie ein eigenständiges Java‑Programm, das Sie direkt kompilieren und ausführen können.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Erwartete Ausgabe**

Wenn Sie `GroupShapeExample.docx` in Microsoft Word öffnen, erscheint das Dokument völlig leer, weil die Gruppierungsform ausgeblendet ist. Wenn Sie die Datei mit dem Word‑„Auswahlbereich“ (`Start → Bearbeiten → Auswählen → Auswahlbereich…`) untersuchen, sehen Sie eine versteckte Gruppe mit dem Namen „GroupShape“. Das Deaktivieren des Augensymbols enthüllt das Rechteck.

## Häufige Fragen und Sonderfall‑Behandlung

| Frage | Antwort |
|----------|--------|
| *Kann ich die Gruppe später wieder einblenden?* | Ja. Rufen Sie die Gruppe über `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` ab und rufen Sie `setHidden(false)` auf. |
| *Was, wenn ich mehrere Formen in derselben Gruppe benötige?* | Rufen Sie für jede zusätzliche Form `group.appendChild(otherShape)` auf. Alle Kinder teilen die Sichtbarkeit und Transformation der Gruppe. |
| *Beeinflusst das Hidden‑Flag das Drucken?* | Versteckte Formen werden standardmäßig **nicht** gedruckt, was dem Verhalten von Word entspricht. |
| *Gibt es einen Performance‑Einfluss, wenn viele versteckte Gruppen existieren?* | Minimal. Versteckte Knoten sind weiterhin Teil des Dokumentbaums, erhöhen jedoch die Renderzeit nicht merklich. |
| *Kann ich weitere Eigenschaften (z. B. Drehung) für die Gruppe festlegen?* | Absolut. Verwenden Sie `group.setRotation(double angle)` oder `group.setLeft(double x)`, `group.setTop(double y)`, um die gesamte Gruppe neu zu positionieren oder zu drehen. |

## Pro‑Tipps

- **Verwenden Sie beschreibende Namen**: Weisen Sie der Gruppe einen aussagekräftigen Namen zu (`group.setName("LogoGroup")`), um die spätere Abfrage zu erleichtern.
- **Batch‑Ausblenden/-Einblenden**: Wenn Sie die Sichtbarkeit mehrerer Gruppen umschalten müssen, iterieren Sie über sie und setzen Sie `Hidden` in einem Durchlauf, um API‑Aufrufe zu reduzieren.
- **Kombinieren Sie mit Lesezeichen**: Kombinieren Sie versteckte Gruppen mit Lesezeichen, um interaktive Vorlagen zu erstellen, die programmgesteuert basierend auf Benutzereingaben angezeigt werden können.

## Nächste Schritte

Jetzt, da Sie **leeres Word-Dokument erstellen**, **wie man Formen gruppiert** und **wie man Formen ausblendet** beherrschen, können Sie Folgendes erkunden:

- Hinzufügen von Bildern zu einer GroupShape (`ShapeType.IMAGE`).
- Anwenden von Rahmen und Füllfarben auf Formen für visuell reichere Darstellungen.
- Programmgesteuerte Nutzung des **Selection Pane**, um alle versteckten Objekte aufzulisten.
- Konvertieren der resultierenden `.docx`‑Datei in PDF unter Beibehaltung versteckter Elemente (verwenden Sie `doc.save("output.pdf")`).

Diese Erweiterungen ermöglichen Ihnen den Aufbau anspruchsvoller Dokumentvorlagen, automatisierter Berichtsgeneratoren und dynamischer, Word‑basierter UI‑Komponenten.

---

*Sie haben gelernt, wie man ein leeres Word‑Dokument erstellt, Zeichenobjekte gruppiert, sie ausblendet und die Datei mit Java speichert. Passen Sie den Code gerne für Ihre eigenen Automatisierungsszenarien an und teilen Sie Ihre Ergebnisse in den Kommentaren!*

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man ein leeres Word-Dokument erstellt und Formen in Java gruppiert](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Wie man Ellipsen‑ und Rechteckformen in einer GroupShape in einem Word‑Dokument mit Aspose.Words erstellt und einfügt](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Ein Word‑Dokument programmgesteuert erstellen, eine Form hinzufügen und ausblenden in Java mit Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)