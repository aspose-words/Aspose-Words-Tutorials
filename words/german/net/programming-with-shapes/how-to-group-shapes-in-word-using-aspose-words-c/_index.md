---
category: general
date: 2026-12-01
description: Erfahren Sie, wie Sie Formen in Word mit Aspose.Words C# gruppieren.
  Diese Schritt‑für‑Schritt‑Anleitung behandelt das Erstellen von Formen, das Gruppieren
  und das Speichern des Dokuments.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: de
lastmod: 2026-12-01
og_description: Wie man Formen in Word mit Aspose.Words C# gruppiert. Folgen Sie diesem
  Tutorial, um Rechtecke, Kreise zu erstellen und sie programmgesteuert zu gruppieren.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Wie man Formen in Word mit Aspose.Words gruppiert – vollständige C#‑Anleitung
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Wie man Formen in Word mit Aspose.Words C# gruppiert
url: /de/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man Formen in Word mit Aspose.Words C# gruppiert

Wenn Sie **wie man Formen in Word gruppiert** für einen Bericht, Flyer oder ein automatisiertes Dokument benötigen, bietet Ihnen dieser Leitfaden eine sofort einsatzbereite Lösung. Mit der Aspose.Words C# API können Sie beliebige Kombinationen aus Rechtecken, Ellipsen oder benutzerdefinierten Zeichnungen erstellen und diese dann zu einer einzigen Gruppierungsform zusammenfassen, die sich wie eine Einheit verhält.

Das Gruppieren von Formen vereinfacht das Positionieren, Skalieren und Anwenden gemeinsamer Formatierungen — genau das, was Sie erwarten, wenn Sie im Word‑UI mehrere Objekte manuell auswählen. In den folgenden Abschnitten gehen wir jeden Schritt durch, erklären, warum jeder Aufruf wichtig ist, und zeigen den vollständigen, ausführbaren Code.

Sie sehen außerdem, wie die **Aspose.Words Form‑Gruppierungs**‑Funktion in die **C# Word Shape API** integriert wird, wie Sie die **InsertGroupShape‑Methode** verwenden und was bei Sonderfällen wie verschachtelten Gruppen oder verschiedenen Dokumentformaten zu beachten ist.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 (oder höher) installiert — Aspose.Words unterstützt .NET Standard 2.0+.
* Eine gültige Aspose.Words‑Lizenz (oder einen kostenlosen Evaluierungsschlüssel), um Wasserzeichen zu vermeiden.
* Visual Studio 2022 (oder eine andere C#‑IDE) zum Erstellen und Ausführen des Beispiels.
* Grundlegende Kenntnisse der C#‑Syntax und des Word‑Objektmodells.

Keine zusätzlichen NuGet‑Pakete sind über `Aspose.Words` hinaus erforderlich.

## Schritt 1: Projekt einrichten und Namespaces importieren

Erstellen Sie ein neues Konsolenprojekt und fügen Sie das Aspose.Words‑Paket hinzu:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Öffnen Sie dann `Program.cs` und fügen Sie die erforderlichen `using`‑Direktiven hinzu:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Diese Namespaces stellen die **C# Word Shape API** bereit, mit der Sie Formen erstellen, positionieren und gruppieren können.

## Schritt 2: Ein leeres Dokument und einen DocumentBuilder erstellen

Ein `Document` repräsentiert die Word‑Datei, während ein `DocumentBuilder` eine fluente Schnittstelle zum Einfügen von Inhalten bietet.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Warum das wichtig ist*: Der Builder verfolgt den Einfügepunkt, sodass jede Form dort erscheint, wo sich der Cursor gerade befindet.

## Schritt 3: Die einzelnen Formen definieren

### 3.1 Rechteckform

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Kreis‑ (Ellipse‑)Form

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Warum das wichtig ist*: Durch das Setzen von `Left` wird der Kreis relativ zum Ursprung des Rechtecks positioniert, was bestimmt, wie sich die beiden Formen überschneiden, sobald sie gruppiert sind.

## Schritt 4: Die Formen zusammen gruppieren

Aspose.Words stellt die Methode `InsertGroupShape` bereit, die ein Array von `Shape`‑Objekten akzeptiert und ein neues übergeordnetes `Shape` zurückgibt, das diese enthält.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Was die Gruppe bewirkt

* Alle untergeordneten Formen bewegen sich gemeinsam, wenn Sie die Gruppe in Word ziehen.
* Das Skalieren der Gruppe ändert proportional die Größe jedes Kindes.
* Sie können weiterhin über `group.GetChildNodes(NodeType.Shape, true)` auf einzelne Mitglieder zugreifen, falls Sie später eine feinkörnige Kontrolle benötigen.

## Schritt 5: Das Dokument speichern

Schreiben Sie schließlich das Dokument auf die Festplatte. Sie können jedes unterstützte Format wählen (`.docx`, `.pdf`, `.html` usw.). Hier speichern wir als Word‑Dokument:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Wenn Sie `GroupShapeExample.docx` in Microsoft Word öffnen, sehen Sie ein Rechteck mit einem teilweise überlappenden Kreis, beide fest in einer einzigen Gruppe eingeschlossen.

## Vollständiges, ausführbares Beispiel

Unten finden Sie das komplette Programm, das Sie kopieren, einfügen und ohne Änderungen ausführen können (abgesehen von der Lizenz, falls Sie eine besitzen).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Erwartete Ausgabe

Beim Ausführen des Programms wird eine Bestätigungszeile ausgegeben, z. B.:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Das Öffnen der erzeugten `.docx`‑Datei zeigt die gruppierten Formen exakt wie beschrieben.

## Häufige Fragen und Sonderfall‑Behandlung

| Frage | Antwort |
|----------|--------|
| **Kann ich mehr als zwei Formen gruppieren?** | Ja. Übergeben Sie beliebig viele `Shape`‑Objekte an `InsertGroupShape`. |
| **Was, wenn ich verschachtelte Gruppen benötige?** | Erstellen Sie eine Gruppe, behandeln Sie diese dann als Form und übergeben Sie sie an einen weiteren `InsertGroupShape`‑Aufruf. |
| **Funktioniert die Gruppe in älteren Word‑Versionen (z. B. Word 2003)?** | Aspose.Words speichert die Gruppe nach dem Office Open XML‑Schema, das ab Word 2007 unterstützt wird. Für Legacy‑`.doc`‑Dateien müssen Sie das Dokument zuerst in das neuere Format konvertieren. |
| **Wie kann ich programmatisch entgruppieren?** | Iterieren Sie über `group.GetChildNodes(NodeType.Shape, true)` und fügen Sie jedes Kind wieder in das Dokument ein, dann entfernen Sie die Gruppierungsform. |
| **Gibt es Performance‑Einbußen bei vielen Gruppen?** | Das Gruppieren selbst ist ressourcenschonend; Performance‑Probleme entstehen erst bei Tausenden von Formen, dann sollten Sie das Layout vereinfachen. |

## Pro‑Tipps für robustes Form‑Gruppieren

* **Setzen Sie `WrapType`** bei jedem Kind, wenn Sie nach dem Gruppieren ein bestimmtes Text‑Wrapping‑Verhalten benötigen.
* **Verwenden Sie `RelativeHorizontalPosition`** und `RelativeVerticalPosition`, um die Gruppe an Seitenränder oder Spalten anzupassen.
* **Wenden Sie eine transparente Füllung** (`FillColor = System.Drawing.Color.Transparent`) auf die Gruppe an, wenn Sie keinen Hintergrundfarb‑Einfluss auf darunterliegenden Inhalt wollen.
* **Lizenz früh setzen**: Rufen Sie `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` auf, bevor Sie ein Dokument erstellen, um Evaluations‑Wasserzeichen zu vermeiden.

## Fazit

In diesem Tutorial haben Sie **gelernt, wie man Formen in Word** mit der Aspose.Words C#‑Bibliothek gruppiert. Wir haben das Erstellen einzelner Formen, deren Positionierung, die Verwendung der **InsertGroupShape‑Methode** und das Speichern des Ergebnisses behandelt. Mit dem bereitgestellten Code können Sie nun komplexe Diagramme automatisieren, markenkonforme Vorlagen erzeugen oder dynamische Berichte erstellen, bei denen zusammengehörige Grafiken stets gemeinsam bleiben.

Als Nächstes können Sie verwandte Themen erkunden, etwa **Text zu einer gruppierten Form hinzufügen**, **Animations‑Effekte anwenden** oder **das gruppierte Dokument nach PDF exportieren** — alles mit derselben **Aspose.Words Shape Grouping**‑API möglich.

Viel Spaß beim Coden und experimentieren Sie gern mit verschiedenen Formen, Farben und Gruppen‑Hierarchien, um Ihre Dokument‑Automatisierungs‑Bedürfnisse zu erfüllen!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, damit Sie weitere API‑Funktionen meistern und alternative Implementierungs‑Ansätze in Ihren Projekten erkunden können.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}