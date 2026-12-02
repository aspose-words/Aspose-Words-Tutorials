---
category: general
date: 2026-12-01
description: Erfahren Sie, wie Sie benutzerdefinierte Word‑Formen in C# verwenden,
  um ein Rechteck einzufügen, mehrere Formen zu gruppieren und Word‑Formen in einem
  Word‑Dokument auszublenden.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: de
lastmod: 2026-12-01
og_description: Custom Shapes Word in C# ermöglicht das Einfügen von Rechteckformen,
  das Gruppieren mehrerer Formen und das Ausblenden von Word‑Formen mit wenigen Codezeilen.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Benutzerdefinierte Word‑Formen in C# – Formen einfügen, gruppieren und ausblenden
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Wie man mit benutzerdefinierten Formen in Word in C# arbeitet
url: /de/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man benutzerdefinierte Shapes in Word mit C# verwendet

Wenn Sie mit benutzerdefinierten Shapes in einer .docx‑Datei arbeiten müssen, zeigt Ihnen dieser Leitfaden den gesamten Prozess. Sie lernen, wie man ein Rechteck‑Shape einfügt, mehrere Shapes gruppiert und ein Word‑Shape mit Aspose.Words für .NET ausblendet.

Das Erstellen und Verwalten von Shapes in Word‑Dokumenten fühlt sich oft wie eine separate UI‑Aufgabe an, aber die programmgesteuerte Kontrolle liefert wiederholbare, automatisierte Ergebnisse. Dieses Tutorial deckt alles ab, was Sie benötigen, von der Projektkonfiguration bis zu einem vollständig ausführbaren Beispiel.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 SDK oder neuer installiert  
* Visual Studio 2022 (oder jede IDE, die .NET unterstützt)  
* Eine Aspose.Words für .NET Lizenz (die kostenlose Testversion funktioniert zum Testen)  

Sie benötigen außerdem einen Verweis auf das NuGet‑Paket `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Erstellen benutzerdefinierter Shapes in Word mit C#

Der erste Schritt besteht darin, ein neues `Document`‑Objekt und einen `DocumentBuilder` zu erstellen. Der Builder stellt Ihnen Methoden zur Verfügung, um Shapes überall im Dokument zu platzieren.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Die Klasse `Document` repräsentiert die gesamte .docx‑Datei, während `DocumentBuilder` wie ein Cursor funktioniert, der es Ihnen ermöglicht, Absätze, Tabellen und Shapes hinzuzufügen.

## Ein Rechteck‑Shape einfügen

Um **ein Rechteck‑Shape einzufügen** zu demonstrieren, rufen Sie `InsertShape` mit `ShapeType.Rectangle` auf. Die Methode erwartet den Shape‑Typ sowie dessen Breite/Höhe in Punkten (1 pt = 1/72 Zoll).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Das Rechteck befindet sich nun auf der aktuellen Seite. Sie können es später verschieben, indem Sie bei Bedarf die Eigenschaften `Left` und `Top` anpassen.

## Ein Ellipsen‑Shape einfügen (optional)

Ein häufiger Begleiter eines Rechtecks ist eine Ellipse. Das Hinzufügen einer Ellipse folgt demselben Muster.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Beide Shapes sind unabhängige Objekte, die Sie einzeln manipulieren können.

## Mehrere Shapes gruppieren

Wenn Sie mehrere Shapes als eine Einheit behandeln möchten, **wie man Shapes gruppiert** Sie, indem Sie ein `GroupShape` erstellen. Die Gruppe fungiert als Container; jede Transformation, die auf die Gruppe angewendet wird, wirkt sich auf alle Kind‑Shapes aus.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

An diesem Punkt sind das Rechteck und die Ellipse **mehrere Shapes gruppieren** zusammen. Sie können die Gruppe als Ganzes drehen, skalieren oder verschieben.

## Ein Word‑Shape ausblenden

Manchmal muss ein Shape in der Dokumentstruktur existieren, aber für den Leser unsichtbar bleiben. Die Eigenschaft `Hidden` implementiert **Word‑Shape ausblenden**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Wenn `Hidden` auf `true` gesetzt ist, erscheint das Shape nicht im gerenderten Dokument, bleibt jedoch im XML erhalten. Das ist nützlich, um Metadaten oder Platzhalter zu speichern, die Sie später programmgesteuert sichtbar machen.

## Das Dokument mit den gruppierten Shapes speichern

Schließlich schreiben Sie das Dokument auf die Festplatte. Die Datei enthält die versteckte Gruppe, die Sie überprüfen können, indem Sie das Dokument in Microsoft Word öffnen und „Versteckten Text anzeigen“ aktivieren (Datei → Optionen → Anzeige).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Das Ausführen des Programms erzeugt `GroupedShapes.docx` im Ausgabeverzeichnis. Beim Öffnen der Datei sind keine sichtbaren Shapes zu sehen, weil die Gruppe versteckt ist, aber das XML verweist weiterhin auf das Rechteck und die Ellipse.

![Custom shapes word example](https://example.com/images/custom-shapes-word.png "Custom shapes word example")

*Der Screenshot veranschaulicht die versteckte Gruppe (nur sichtbar, wenn versteckter Text aktiviert ist).*

## Häufige Variationen und Sonderfälle

### Mehr als zwei Shapes hinzufügen

Sie können beliebig viele Shapes zu einem `GroupShape` hinzufügen. Rufen Sie einfach `groupShape.AppendChild` für jedes neue Shape auf. Beachten Sie, dass jedes Kind mit derselben `DocumentBuilder`‑Instanz erstellt werden muss; andernfalls erhalten Sie eine `ArgumentException`.

### Sichtbarkeit nach dem Speichern ändern

Wenn Sie ein verstecktes Shape später sichtbar machen müssen, laden Sie das Dokument, finden die Gruppe und setzen `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Shapes relativ zum Text positionieren

Standardmäßig werden eingefügte Shapes an den Absatz verankert, an dem sich der Builder befindet. Um sie an einer bestimmten Seite oder einem Rand zu verankern, passen Sie die Eigenschaften `RelativeHorizontalPosition` und `RelativeVerticalPosition` an.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Kompatibilität mit älteren Word‑Versionen

Aspose.Words schreibt das moderne Open‑XML‑Format, das Word 2007 und neuere Versionen lesen können. Wenn Sie Word 2003 unterstützen müssen, speichern Sie das Dokument als `.doc` statt `.docx`. Die Shape‑APIs bleiben unverändert.

## Praktische Tipps

* **Pro‑Tipp:** Setzen Sie `Shape.WrapType = WrapType.None`, wenn das Shape über dem Text schweben soll, ohne das Layout zu beeinflussen.  
* **Achtung:** Das Hinzufügen eines Shapes zu einer Gruppe, die bereits dieselbe Shape‑Instanz enthält, löst eine `InvalidOperationException` aus. Erstellen Sie immer ein neues Shape, bevor Sie es anhängen.  
* **Leistungshinweis:** Das Gruppieren vieler Shapes kann die Dateigröße erhöhen, da die Geometrie jedes Shapes separat gespeichert wird. Wenn Sie nur ein visuelles Composite benötigen, ziehen Sie in Betracht, ein einzelnes Shape mit einem komplexen Pfad zu zeichnen, anstatt einer Gruppe.

## Vollständige Quellcode‑Auflistung

Unten finden Sie das komplette, sofort ausführbare Programm. Kopieren Sie es in ein neues Konsolenprojekt, stellen Sie das NuGet‑Paket wieder her und führen Sie es aus.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Das Ausführen des Programms erzeugt `GroupedShapes.docx`. Beim Öffnen der Datei in Word sind keine sichtbaren Shapes zu sehen, sofern kein versteckter Text angezeigt wird, was bestätigt, dass **Word‑Shape ausblenden** wie erwartet funktioniert hat.

## Fazit

Sie wissen jetzt, wie Sie **benutzerdefinierte Shapes in Word** in C# verwenden, um ein Rechteck‑Shape einzufügen, **mehrere Shapes gruppieren** und **Word‑Shape ausblenden**, wenn nötig. Das vollständige Beispiel demonstriert einen praktischen Workflow, den Sie an komplexere Dokument‑Generierungsszenarien anpassen können, etwa dynamische Diagramme, Platzhalter für spätere Daten oder interaktive Vorlagen.

**Nächste Schritte**

* Weitere Shape‑Typen wie `ShapeType.Polygon` oder `ShapeType.Line` erkunden.  
* Gruppierte Shapes mit Inhaltssteuerelementen kombinieren, um wiederverwendbare Vorlagen zu erstellen.  
* Erfahren Sie, wie Sie das Dokument in PDF exportieren, wobei die Shape‑Eigenschaften erhalten bleiben.

Fühlen Sie sich frei, mit dem Code zu experimentieren, Abmessungen anzupassen oder Text in die Shapes einzufügen. Das Beherrschen benutzerdefinierter Shapes in Word öffnet die Tür zu anspruchsvoller Word‑Automatisierung, die über reinen Text hinausgeht. Viel Spaß beim Coden!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man ein Shape einfügt und mehrere Shapes mit Aspose.Words DocumentBuilder in C# gruppiert](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Rechteck‑Shape erstellen und mehrere Shapes in C# gruppieren](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Wie man Shapes in Word mit C# und Aspose.Words gruppiert](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}