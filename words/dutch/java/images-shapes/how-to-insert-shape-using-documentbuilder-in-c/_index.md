---
category: general
date: 2026-11-28
description: Vorm invoegen met DocumentBuilder in C# om gegroepeerde vormen te maken
  in een DOCX‑bestand. Volg deze stapsgewijze Aspose.Words‑gids met volledige code.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: nl
lastmod: 2026-11-28
og_description: Vorm invoegen met DocumentBuilder in C# om gegroepeerde rechthoekvormen
  te maken in een DOCX‑bestand. Leer de volledige code, waarom elke stap belangrijk
  is, en hoe je het kunt uitbreiden.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Vorm invoegen met DocumentBuilder in C# – volledige gids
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
title: Hoe een vorm in te voegen met DocumentBuilder in C#
url: /nl/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een vorm in te voegen met DocumentBuilder in C#

Als je **een vorm wilt invoegen met DocumentBuilder** in een .docx‑bestand, laat deze tutorial je precies zien hoe je dat doet met Aspose.Words voor .NET. Of je nu contracten, rapporten of aangepaste diagrammen genereert, je leert een groepsvorm te maken, een rechthoek toe te voegen en het resultaat op te slaan — alles in een paar beknopte regels C#.

Werken met vormen wordt eenvoudig zodra je de relatie tussen **DocumentBuilder**, **GroupShape** en individuele **Rectangle‑shape**‑objecten begrijpt. Aan het einde van deze gids heb je een herbruikbare code‑snippet, weet je waarom elke aanroep nodig is en kun je het patroon aanpassen voor andere vormtypen.

## Vereisten

Zorg er voordat je begint voor dat je het volgende hebt:

* .NET 6.0 (of later) geïnstalleerd.
* Een geldige Aspose.Words voor .NET‑licentie of een tijdelijke evaluatielicentie.
* Basiskennis van C# en Visual Studio (of een andere IDE naar keuze).

Er zijn geen extra NuGet‑pakketten nodig naast `Aspose.Words`.

## Waar de tutorial over gaat

* Een lege `Document` en een `DocumentBuilder` aanmaken.
* Een **groepsvorm** invoegen die fungeert als container.
* Een **rechthoek‑vorm** aan de container toevoegen.
* Het document opslaan op schijf.
* Het patroon uitbreiden naar andere vormtypen.

Je ziet het volledige, uitvoerbare programma en een korte bespreking van het doel van elke stap.

## Stap 1: Het project opzetten en namespaces importeren

Maak een nieuw console‑project en voeg de Aspose.Words‑referentie toe:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Importeer in `Program.cs` de benodigde namespaces:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Deze namespaces geven je toegang tot `Document`, `DocumentBuilder` en de vorm‑gerelateerde klassen die nodig zijn voor **C#‑vorminvoeging**.

## Stap 2: Het document en DocumentBuilder initialiseren

Het eerste wat je doet wanneer je **een vorm wilt invoegen met DocumentBuilder** is een lege `Document` maken en er een `DocumentBuilder` aan koppelen. De builder biedt vloeiende methoden voor het toevoegen van inhoud, inclusief vormen.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Waarom dit belangrijk is*: `Document` vertegenwoordigt het volledige Word‑bestand in het geheugen. `DocumentBuilder` is de primaire API voor het vullen van dat document. Zonder een builder kun je geen `InsertShape` of `InsertGroupShape` aanroepen.

## Stap 3: Een groepsvorm invoegen als container

Een **groepsvorm** groepeert meerdere tekenobjecten zodat ze samen bewegen en schalen. Dit is handig voor samengestelde diagrammen of wanneer je verschillende vormen als één eenheid wilt behandelen.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` retourneert een `GroupShape`‑object dat wordt geplaatst op de huidige cursorpositie. Later kun je de grootte, positie of rotatie aanpassen.

## Stap 4: Een rechthoek‑vorm invoegen en aan de groep toevoegen

Nu voegen we een **rechthoek‑vorm** toe — een van de meest voorkomende vormtypen. Je kunt `ShapeType.RECTANGLE` vervangen door een andere `ShapeType` (bijv. `ELLIPSE`, `POLYLINE`) om verschillende grafieken te maken.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Waarom we `AppendChild` gebruiken*: De rechthoek wordt aangemaakt in het hoofd‑story van het document, maar we willen dat hij tot de groep behoort. `AppendChild` verplaatst de rechthoek naar de interne collectie van de groep, zodat hij de transformaties van de groep erft.

Je kunt ook vulkleur, lijnstijl of tekst in de rechthoek instellen:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Deze optionele instellingen laten zien hoe je het uiterlijk van de vorm kunt aanpassen.

## Stap 5: Het document opslaan

Tot slot slaan we het document op schijf op. De `Save`‑methode schrijft automatisch het DOCX‑bestand weg, inclusief alle gegroepeerde vormen.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Wanneer je het gegenereerde bestand opent in Microsoft Word, zie je één gegroepeerd object met een lichtblauwe rechthoek met het label “Demo”.

## Volledig, uitvoerbaar voorbeeld

Hieronder staat het complete programma dat je kunt kopiëren, plakken en uitvoeren. Het bevat alle bovenstaande stappen plus een paar nuttige opmerkingen.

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

### Verwachte output

Het uitvoeren van het programma maakt `GroupShape.docx`. Het openen van het bestand toont:

* Eén **groepsvorm** die één **rechthoek‑vorm** bevat.
* De rechthoek is 100 pt × 50 pt, gevuld met lichtblauw, met een donkerblauwe rand en de tekst “Demo”.
* De groep kan als geheel worden geselecteerd en vergroot of geroteerd, waardoor de rechthoek uniform wordt aangepast.

## Het patroon uitbreiden

### Meer vormen toevoegen

Je kunt extra vormen (bijv. `ShapeType.Ellipse`) aan dezelfde `GroupShape` toevoegen:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Positie van de groep wijzigen

Nadat je alle kind‑vormen hebt toegevoegd, wil je misschien de hele groep verplaatsen:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Andere vormtypen gebruiken

Aspose.Words ondersteunt veel `ShapeType`‑waarden, zoals `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Vervang `ShapeType.Rectangle` door elk ander enum‑lid om andere visuals te krijgen.

## Veelvoorkomende valkuilen en pro‑tips

| Probleem | Waarom het gebeurt | Oplossing |
|----------|--------------------|-----------|
| Vormen verschijnen op de verkeerde pagina | De cursor van de builder is verplaatst vóór het invoegen van de groep | Roep `builder.MoveToDocumentEnd()` aan of stel `builder.CurrentParagraph` in vóór `InsertGroupShape`. |
| Groep bevat de vorm niet | Je hebt `InsertShape` aangeroepen na de groep maar `AppendChild` vergeten | Gebruik altijd `groupShape.AppendChild(shape)` om de vorm aan de groep te koppelen. |
| Opgeslagen bestand is corrupt | Ontbrekende licentie leidt tot evaluatiewatermerken die het bestand afkappen | Pas een geldige licentie toe (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusie

Je weet nu hoe je **een vorm kunt invoegen met DocumentBuilder** om gegroepeerde graphics te bouwen in een Word‑document met C#. De volledige oplossing maakt een `GroupShape`, voegt een `Rectangle shape` toe, past het uiterlijk aan en slaat het bestand op. Vanaf hier kun je experimenteren met andere vormtypen, meerdere groepen of dynamische positionering om te voldoen aan je document‑generatiebehoeften.

---

*Volgende stappen*: Verken **groepsvorm‑transformaties** (rotatie, schalen), voeg **afbeeldingen** toe binnen groepen, of genereer flow‑chart‑achtige diagrammen door verschillende vormen te combineren. Al deze mogelijkheden bouwen voort op dezelfde **Aspose.Words DocumentBuilder**‑basisprincipes die hier worden getoond.


## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}