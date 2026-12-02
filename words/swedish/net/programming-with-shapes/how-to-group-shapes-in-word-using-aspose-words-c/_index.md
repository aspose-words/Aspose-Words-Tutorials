---
category: general
date: 2026-12-01
description: Lär dig hur du grupperar former i Word med Aspose.Words C#. Denna steg‑för‑steg‑guide
  täcker skapande av former, gruppering och sparande av dokumentet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: sv
lastmod: 2026-12-01
og_description: Hur man grupperar former i Word med Aspose.Words C#. Följ den här
  handledningen för att skapa rektanglar, cirklar och gruppera dem programatiskt.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Hur man grupperar former i Word med Aspose.Words – komplett C#‑guide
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
title: Hur man grupperar former i Word med Aspose.Words C#
url: /sv/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man grupperar former i Word med Aspose.Words C#

Om du behöver **gruppera former i Word** för en rapport, flyer eller ett automatiserat dokument, ger den här guiden dig en färdig‑till‑körning‑lösning. Med Aspose.Words C# API kan du skapa vilken kombination som helst av rektanglar, ellipser eller anpassade ritningar och sedan samla dem i en enda gruppform som beter sig som en enhet.

Att gruppera former förenklar placering, storleksändring och tillämpning av gemensam formatering – exakt vad du förväntar dig när du manuellt markerar flera objekt i Word‑gränssnittet. I följande avsnitt går vi igenom varje steg, förklarar varför varje anrop är viktigt och visar den kompletta, körbara koden.

Du kommer också att se hur **Aspose.Words shape grouping**‑funktionen integreras med **C# Word shape API**, hur du använder **InsertGroupShape‑metoden**, och vad du bör tänka på för kantfall som nästlade grupper eller olika dokumentformat.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 (eller senare) installerat – Aspose.Words stöder .NET Standard 2.0+.
* En giltig Aspose.Words‑licens (eller en gratis utvärderingsnyckel) för att undvika vattenstämplar.
* Visual Studio 2022 (eller någon C#‑IDE) för att bygga och köra exemplet.
* Grundläggande kunskap om C#‑syntax och Word‑objektmodellen.

Inga ytterligare NuGet‑paket krävs utöver `Aspose.Words`.

## Steg 1: Ställ in projektet och importera namnrymder

Skapa ett nytt konsolprojekt och lägg till Aspose.Words‑paketet:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Öppna sedan `Program.cs` och lägg till de nödvändiga `using`‑direktiven:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Dessa namnrymder exponerar **C# Word shape API** som låter dig bygga, placera och gruppera former.

## Steg 2: Skapa ett tomt dokument och en DocumentBuilder

Ett `Document` representerar Word‑filen, medan en `DocumentBuilder` erbjuder ett flytande gränssnitt för att infoga innehåll.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Varför detta är viktigt*: Buildern spårar infogningspunkten, så varje form du lägger till kommer att visas där markören för närvarande befinner sig.

## Steg 3: Definiera de enskilda formerna

### 3.1 Rektangel form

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

### 3.2 Cirkel (ellips) form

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

*Varför detta är viktigt*: Genom att sätta `Left` positioneras cirkeln relativt rektangelns ursprung, vilket bestämmer hur de två formerna överlappar när de har grupperats.

## Steg 4: Gruppera formerna tillsammans

Aspose.Words tillhandahåller `InsertGroupShape`‑metoden, som accepterar en array av `Shape`‑objekt och returnerar en ny föräldra‑`Shape` som innehåller dem.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Vad gruppen gör

* Alla underordnade former flyttar tillsammans när du drar gruppen i Word.  
* Storleksändring av gruppen skalar varje underordnad proportionellt.  
* Du kan fortfarande komma åt enskilda medlemmar via `group.GetChildNodes(NodeType.Shape, true)` om du senare behöver fin‑granulär kontroll.

## Steg 5: Spara dokumentet

Skriv slutligen dokumentet till disk. Du kan välja vilket som helst av de stödjade formaten (`.docx`, `.pdf`, `.html`, osv.). Här sparar vi som ett Word‑dokument:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

När du öppnar `GroupShapeExample.docx` i Microsoft Word kommer du att se en rektangel med en cirkel som delvis överlappar den, båda låsta i en enda grupp.

## Fullt, körbart exempel

Nedan är det kompletta programmet som du kan kopiera, klistra in och köra utan modifiering (förutom licensen om du har en).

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

### Förväntat resultat

Att köra programmet skriver ut en bekräftelsesats, till exempel:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Att öppna den genererade `.docx`‑filen visar de grupperade formerna exakt som beskrivits.

## Vanliga frågor och hantering av kantfall

| Fråga | Svar |
|----------|--------|
| **Kan jag gruppera mer än två former?** | Ja. Skicka valfritt antal `Shape`‑objekt till `InsertGroupShape`. |
| **Vad händer om jag behöver nästlade grupper?** | Skapa en grupp, behandla sedan den gruppen som en form och skicka den till ett annat `InsertGroupShape`‑anrop. |
| **Fungerar gruppen i äldre Word‑versioner (t.ex. Word 2003)?** | Aspose.Words sparar gruppen med Office Open XML‑schemat, vilket stöds av Word 2007+. För äldre `.doc`‑filer måste du först konvertera dokumentet till det nyare formatet. |
| **Hur avgrupperar jag programatiskt?** | Iterera över `group.GetChildNodes(NodeType.Shape, true)` och sätt in varje underordnad tillbaka i dokumentet, ta sedan bort gruppformen. |
| **Finns det någon prestandapåverkan med många grupper?** | Gruppering i sig är billig; prestandaproblem uppstår först när du hanterar tusentals former, då bör du överväga att förenkla layouten. |

## Proffstips för robust formgruppering

* **Ställ in `WrapType`** på varje underordnad form om du behöver specifikt textomslag efter gruppering.  
* **Använd `RelativeHorizontalPosition`** och `RelativeVerticalPosition` för att göra gruppen responsiv mot sidmarginaler eller kolumner.  
* **Applicera en transparent fyllning** (`FillColor = System.Drawing.Color.Transparent`) på gruppen om du inte vill att någon bakgrundsfärg ska störa underliggande innehåll.  
* **Licensiera tidigt**: Anropa `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` innan du skapar något dokument för att undvika utvärderingsvattenstämplar.

## Slutsats

I den här handledningen har du lärt dig **hur man grupperar former i Word** med Aspose.Words C#‑biblioteket. Vi gick igenom hur man skapar enskilda former, placerar dem, använder **InsertGroupShape‑metoden** och sparar resultatet. Med den medföljande koden kan du nu automatisera komplex diagramskapning, generera varumärkta mallar eller bygga dynamiska rapporter som håller relaterade grafikobjekt tillsammans.

Nästa steg är att utforska relaterade ämnen såsom **lägga till text i en grupperad form**, **tillämpa animationseffekter**, eller **exportera det grupperade dokumentet till PDF** – allt möjligt med samma **Aspose.Words shape grouping**‑API.

Lycka till med kodandet, och känn dig fri att experimentera med olika former, färger och grupphierarkier för att passa dina behov av dokumentautomatisering!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger vidare på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}