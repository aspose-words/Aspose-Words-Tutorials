---
category: general
date: 2026-12-01
description: Leer hoe je vormen groepeert in Word met Aspose.Words C#. Deze stapsgewijze
  handleiding behandelt het maken van vormen, groeperen en het opslaan van het document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: nl
lastmod: 2026-12-01
og_description: Hoe vormen te groeperen in Word met Aspose.Words C#. Volg deze tutorial
  om rechthoeken, cirkels te maken en ze programmatisch te groeperen.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Hoe vormen te groeperen in Word met Aspose.Words – volledige C#‑gids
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
title: Hoe vormen te groeperen in Word met Aspose.Words C#
url: /nl/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe vormen groeperen in Word met Aspose.Words C#

Als je **hoe vormen te groeperen in Word** nodig hebt voor een rapport, flyer of geautomatiseerd document, biedt deze gids een kant‑klaar werkende oplossing. Met de Aspose.Words C# API kun je elke combinatie van rechthoeken, ellipsen of aangepaste tekeningen maken en deze vervolgens bundelen in één groepsvorm die zich als één geheel gedraagt.

Het groeperen van vormen vereenvoudigt positionering, schalen en het toepassen van collectieve opmaak — precies wat je verwacht wanneer je handmatig meerdere objecten selecteert in de Word‑UI. In de volgende secties lopen we elke stap door, leggen we uit waarom elke aanroep belangrijk is, en tonen we de volledige, uitvoerbare code.

Je ziet ook hoe de **Aspose.Words shape grouping**‑functie integreert met de **C# Word shape API**, hoe je de **InsertGroupShape method** gebruikt, en waar je op moet letten bij randgevallen zoals geneste groepen of verschillende documentformaten.

## Vereisten

* .NET 6.0 (of later) geïnstalleerd – Aspose.Words ondersteunt .NET Standard 2.0+.
* Een geldige Aspose.Words‑licentie (of een gratis evaluatiesleutel) om watermerken te vermijden.
* Visual Studio 2022 (of een andere C#‑IDE) om het voorbeeld te bouwen en uit te voeren.
* Basiskennis van C#‑syntaxis en het Word‑objectmodel.

Er zijn geen extra NuGet‑pakketten nodig naast `Aspose.Words`.

## Stap 1: Het project instellen en namespaces importeren

Maak een nieuw console‑project en voeg het Aspose.Words‑pakket toe:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Open vervolgens `Program.cs` en voeg de vereiste `using`‑directieven toe:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Deze namespaces exposen de **C# Word shape API** die je in staat stelt vormen te bouwen, te positioneren en te groeperen.

## Stap 2: Een leeg document en een DocumentBuilder maken

Een `Document` vertegenwoordigt het Word‑bestand, terwijl een `DocumentBuilder` een vloeiende interface biedt voor het invoegen van inhoud.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Waarom dit belangrijk is*: De builder houdt de invoegpositie bij, zodat elke vorm die je toevoegt verschijnt op de plek waar de cursor zich momenteel bevindt.

## Stap 3: Definieer de individuele vormen

### 3.1 Rechthoekvorm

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

### 3.2 Cirkel (ellips) vorm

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

*Waarom dit belangrijk is*: Het instellen van `Left` positioneert de cirkel relatief ten opzichte van de oorsprong van de rechthoek, wat bepaalt hoe de twee vormen overlappen zodra ze gegroepeerd zijn.

## Stap 4: Groepeer de vormen samen

Aspose.Words biedt de `InsertGroupShape`‑methode, die een array van `Shape`‑objecten accepteert en een nieuwe bovenliggende `Shape` retourneert die ze bevat.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Wat de groep doet

* Alle onderliggende vormen bewegen samen wanneer je de groep in Word versleept.
* Het schalen van de groep schaalt elk onderliggend element proportioneel.
* Je kunt nog steeds individuele leden benaderen via `group.GetChildNodes(NodeType.Shape, true)` als je later fijnmazige controle nodig hebt.

## Stap 5: Sla het document op

Schrijf tenslotte het document naar schijf. Je kunt elk ondersteund formaat kiezen (`.docx`, `.pdf`, `.html`, enz.). Hier slaan we het op als een Word‑document:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Wanneer je `GroupShapeExample.docx` opent in Microsoft Word, zie je een rechthoek met een cirkel die er gedeeltelijk overheen ligt, beide vergrendeld binnen één enkele groep.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat het complete programma dat je kunt kopiëren, plakken en uitvoeren zonder wijziging (behalve de licentie als je die hebt).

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

### Verwachte uitvoer

Het uitvoeren van het programma print een bevestigingsregel, bijvoorbeeld:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Het openen van de gegenereerde `.docx` toont de gegroepeerde vormen precies zoals beschreven.

## Veelgestelde vragen en afhandeling van randgevallen

| Vraag | Antwoord |
|----------|--------|
| **Kan ik meer dan twee vormen groeperen?** | Ja. Geef elk aantal `Shape`‑objecten door aan `InsertGroupShape`. |
| **Wat als ik geneste groepen nodig heb?** | Maak een groep, behandel die groep vervolgens als een vorm en geef deze door aan een andere `InsertGroupShape`‑aanroep. |
| **Werkt de groep in oudere Word‑versies (bijv. Word 2003)?** | Aspose.Words slaat de groep op met het Office Open XML‑schema, dat wordt ondersteund door Word 2007+. Voor legacy `.doc`‑bestanden moet je het document eerst converteren naar het nieuwere formaat. |
| **Hoe kan ik programmatically ungroupen?** | Itereer over `group.GetChildNodes(NodeType.Shape, true)` en voeg elk kind weer in het document in, verwijder daarna de groepsvorm. |
| **Is er een prestatie‑impact bij veel groepen?** | Groeperen zelf is goedkoop; prestatie‑problemen ontstaan alleen bij duizenden vormen, dan moet je overwegen de lay‑out te vereenvoudigen. |

## Pro‑tips voor robuuste vormgroepering

* **Stel `WrapType`** in op elke onderliggende vorm als je specifiek tekstomloopgedrag nodig hebt na het groeperen.
* **Gebruik `RelativeHorizontalPosition`** en `RelativeVerticalPosition` om de groep responsief te maken ten opzichte van paginamarges of kolommen.
* **Pas een transparante vulling toe** (`FillColor = System.Drawing.Color.Transparent`) op de groep als je geen achtergrondkleur wilt die interfereert met onderliggende inhoud.
* **Licentie vroeg**: Roep `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` aan vóór het aanmaken van een document om evaluatiewatermerken te vermijden.

## Conclusie

In deze tutorial heb je **hoe vormen te groeperen in Word** geleerd met de Aspose.Words C#‑bibliotheek. We hebben het maken van individuele vormen, hun positionering, het gebruik van de **InsertGroupShape method** en het opslaan van het resultaat behandeld. Met de meegeleverde code kun je nu complexe diagrammen automatiseren, merkgebonden sjablonen genereren of dynamische rapporten bouwen waarbij gerelateerde grafische elementen samen blijven.

Vervolgens kun je verwante onderwerpen verkennen, zoals **tekst toevoegen aan een gegroepeerde vorm**, **animatie‑effecten toepassen**, of **het gegroepeerde document exporteren naar PDF** — alles haalbaar met dezelfde **Aspose.Words shape grouping**‑API.

Veel programmeerplezier, en voel je vrij om te experimenteren met verschillende vormen, kleuren en groepshiërarchieën om aan je document‑automatiseringsbehoeften te voldoen!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat complete werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Groepvorm maken in Word‑document met Aspose.Words voor .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Hoe vorm in te voegen en meerdere vormen te groeperen met Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Vormen groeperen in Word met Aspose.Words – Complete C#‑gids](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}