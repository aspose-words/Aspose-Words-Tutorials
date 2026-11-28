---
category: general
date: 2026-11-28
description: Form mit DocumentBuilder in C# einfügen, um gruppierte Formen in einer
  DOCX‑Datei zu erstellen. Folgen Sie dieser Schritt‑für‑Schritt‑Anleitung von Aspose.Words
  mit vollständigem Code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: de
lastmod: 2026-11-28
og_description: Form mit DocumentBuilder in C# einfügen, um gruppierte Rechteckformen
  in einer DOCX-Datei zu erstellen. Lernen Sie den vollständigen Code, warum jeder
  Schritt wichtig ist, und wie Sie ihn erweitern können.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Form einfügen mit DocumentBuilder in C# – vollständige Anleitung
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Wie man mit DocumentBuilder in C# eine Form einfügt
url: /de/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# So fügen Sie Formen mit DocumentBuilder in C# ein

Wenn Sie **eine Form mit DocumentBuilder** in einer .docx-Datei einfügen müssen, zeigt Ihnen dieses Tutorial genau, wie Sie das mit Aspose.Words für .NET erledigen. Egal, ob Sie Verträge, Berichte oder benutzerdefinierte Diagramme erstellen, Sie lernen, eine Gruppenform zu erstellen, ein Rechteck hinzuzufügen und das Ergebnis zu speichern – alles in wenigen prägnanten Zeilen C#.

Die Arbeit mit Formen wird unkompliziert, sobald Sie die Beziehung zwischen **DocumentBuilder**, **GroupShape** und einzelnen **Rectangle shape**‑Objekten verstehen. Am Ende dieses Leitfadens besitzen Sie ein wiederverwendbares Code‑Snippet, wissen, warum jeder Aufruf erforderlich ist, und können das Muster für andere Formtypen anpassen.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 (oder höher) installiert.
* Eine gültige Aspose.Words für .NET Lizenz oder eine temporäre Evaluierungslizenz.
* Grundlegende Kenntnisse in C# und Visual Studio (oder einer IDE Ihrer Wahl).

Weitere NuGet‑Pakete sind über `Aspose.Words` hinaus nicht erforderlich.

## Was das Tutorial behandelt

* Erstellen eines leeren `Document` und eines `DocumentBuilder`.
* Einfügen einer **GroupShape**, die als Container dient.
* Hinzufügen einer **Rectangle shape** zum Container.
* Speichern des Dokuments auf dem Datenträger.
* Erweitern des Musters auf andere Formtypen.

Sie sehen das vollständige, ausführbare Programm und eine kurze Erläuterung des Zwecks jedes Schrittes.

## Schritt 1: Projekt einrichten und Namespaces importieren

Erstellen Sie ein neues Konsolenprojekt und fügen Sie den Aspose.Words‑Verweis hinzu:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Importieren Sie in `Program.cs` die erforderlichen Namespaces:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Diese Namespaces geben Ihnen Zugriff auf `Document`, `DocumentBuilder` und die formbezogenen Klassen, die für **C# shape insertion** benötigt werden.

## Schritt 2: Dokument und DocumentBuilder initialisieren

Der erste Schritt, wenn Sie **eine Form mit DocumentBuilder** einfügen möchten, besteht darin, ein leeres `Document` zu erstellen und einen `DocumentBuilder` daran zu binden. Der Builder stellt fluente Methoden zum Hinzufügen von Inhalten bereit, einschließlich Formen.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Warum das wichtig ist*: `Document` repräsentiert die gesamte Word‑Datei im Speicher. `DocumentBuilder` ist die primäre API zum Befüllen dieses Dokuments. Ohne Builder können Sie `InsertShape` oder `InsertGroupShape` nicht aufrufen.

## Schritt 3: Eine GroupShape als Container einfügen

Eine **GroupShape** gruppiert mehrere Zeichenobjekte, sodass sie gemeinsam verschoben und skaliert werden. Das ist nützlich für zusammengesetzte Diagramme oder wenn Sie mehrere Formen als Einheit behandeln wollen.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` gibt ein `GroupShape`‑Objekt zurück, das an der aktuellen Cursor‑Position platziert wird. Sie können später Größe, Position oder Drehung anpassen.

## Schritt 4: Ein Rechteck einfügen und zur Gruppe hinzufügen

Jetzt fügen wir eine **Rectangle shape** hinzu – einen der am häufigsten verwendeten Formtypen. Sie können `ShapeType.RECTANGLE` durch jeden anderen `ShapeType` (z. B. `ELLIPSE`, `POLYLINE`) ersetzen, um unterschiedliche Grafiken zu erzeugen.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Warum wir `AppendChild` verwenden*: Das Rechteck wird im Haupt‑Story des Dokuments erstellt, wir möchten jedoch, dass es zur Gruppe gehört. `AppendChild` verschiebt das Rechteck in die interne Sammlung der Gruppe, sodass es die Transformationen der Gruppe erbt.

Sie können außerdem Füllfarbe, Linienstil oder Text im Rechteck festlegen:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Diese optionalen Einstellungen zeigen, wie Sie das Aussehen der Form anpassen können.

## Schritt 5: Dokument speichern

Zum Schluss speichern Sie das Dokument auf dem Datenträger. Die `Save`‑Methode schreibt die DOCX‑Datei automatisch, einschließlich aller gruppierten Formen.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Wenn Sie die erzeugte Datei in Microsoft Word öffnen, sehen Sie ein einzelnes gruppiertes Objekt, das ein hellblaues Rechteck mit der Beschriftung „Demo“ enthält.

## Vollständiges, ausführbares Beispiel

Unten finden Sie das komplette Programm, das Sie kopieren, einfügen und ausführen können. Es enthält alle oben genannten Schritte sowie einige hilfreiche Kommentare.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Erwartete Ausgabe

Beim Ausführen des Programms wird `GroupShape.docx` erstellt. Das Öffnen der Datei zeigt:

* Eine einzelne **GroupShape**, die ein **Rectangle shape** enthält.
* Das Rechteck ist 100 pt × 50 pt groß, hellblau gefüllt, mit einem dunkelblauen Rand und dem Text „Demo“.
* Die Gruppe kann als Ganzes ausgewählt und skaliert oder rotiert werden, wodurch das Rechteck einheitlich beeinflusst wird.

## Erweiterung des Musters

### Weitere Formen hinzufügen

Sie können zusätzliche Formen (z. B. `ShapeType.Ellipse`) zur selben `GroupShape` anhängen:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Gruppenpositionierung ändern

Nachdem Sie alle Kindformen hinzugefügt haben, möchten Sie möglicherweise die gesamte Gruppe verschieben:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Verwendung anderer Formtypen

Aspose.Words unterstützt viele `ShapeType`‑Werte, wie `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Ersetzen Sie `ShapeType.Rectangle` durch ein anderes Enum‑Element, um unterschiedliche Visualisierungen zu erhalten.

## Häufige Fallstricke und Profi‑Tipps

| Problem | Warum es passiert | Lösung |
|---------|-------------------|--------|
| Formen erscheinen auf der falschen Seite | Der Cursor des Builders wurde vor dem Einfügen der Gruppe verschoben | Rufen Sie `builder.MoveToDocumentEnd()` auf oder setzen Sie `builder.CurrentParagraph` vor `InsertGroupShape`. |
| Gruppe enthält die Form nicht | Sie haben `InsertShape` nach der Gruppe aufgerufen, aber `AppendChild` vergessen | Verwenden Sie stets `groupShape.AppendChild(shape)`, um die Form der Gruppe hinzuzufügen. |
| Gespeicherte Datei ist beschädigt | Fehlende Lizenz führt zu Evaluierungs‑Wasserzeichen, die die Datei abschneiden | Laden Sie eine gültige Lizenz (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Fazit

Sie wissen jetzt, wie Sie **eine Form mit DocumentBuilder** einfügen, um gruppierte Grafiken in einem Word‑Dokument mit C# zu erstellen. Die vollständige Lösung erzeugt eine `GroupShape`, fügt eine `Rectangle shape` hinzu, passt deren Aussehen an und speichert die Datei. Von hier aus können Sie mit anderen Formtypen, mehreren Gruppen oder dynamischer Positionierung experimentieren, um Ihren Dokument‑Generierungsanforderungen gerecht zu werden.

---

*Weiterführende Schritte*: Erkunden Sie **GroupShape**‑Transformationen (Drehung, Skalierung), betten Sie **Bilder** in Gruppen ein oder erzeugen Sie Flussdiagramm‑ähnliche Diagramme, indem Sie mehrere Formen kombinieren. All dies baut auf denselben **Aspose.Words DocumentBuilder**‑Grundlagen auf, die hier demonstriert wurden.

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man Formen einfügt und mehrere Formen mit Aspose.Words DocumentBuilder in C# gruppiert](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [GroupShape in Word-Dokument mit Aspose.Words für .NET erstellen](/words/english/net/working-with-shapes/add-group-shape/)
- [Inhalte mit DocumentBuilder in Aspose.Words für .NET einfügen](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}