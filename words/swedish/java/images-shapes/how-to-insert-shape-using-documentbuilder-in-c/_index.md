---
category: general
date: 2026-11-28
description: Infoga form med DocumentBuilder i C# för att skapa grupperade former
  i en DOCX‑fil. Följ denna steg‑för‑steg Aspose.Words‑guide med fullständig kod.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: sv
lastmod: 2026-11-28
og_description: Infoga form med DocumentBuilder i C# för att skapa grupperade rektangelformer
  i en DOCX-fil. Lär dig hela koden, varför varje steg är viktigt och hur du kan utöka
  den.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Infoga form med DocumentBuilder i C# – komplett guide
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
title: Hur man infogar en form med DocumentBuilder i C#
url: /sv/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man infogar form med DocumentBuilder i C#

Om du behöver **insert shape using DocumentBuilder** i en .docx‑fil, visar den här handledningen exakt hur du gör det med Aspose.Words för .NET. Oavsett om du genererar kontrakt, rapporter eller anpassade diagram, kommer du att lära dig att skapa en gruppform, lägga till en rektangel och spara resultatet—allt på några korta rader C#.

Att arbeta med former blir enkelt när du förstår förhållandet mellan **DocumentBuilder**, **GroupShape** och enskilda **Rectangle shape**‑objekt. I slutet av den här guiden har du ett återanvändbart kodexempel, vet varför varje anrop krävs och är redo att anpassa mönstret för andra formtyper.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 (eller senare) installerat.
* En giltig Aspose.Words för .NET‑licens eller en tillfällig utvärderingslicens.
* Grundläggande kunskap om C# och Visual Studio (eller någon IDE du föredrar).

Inga ytterligare NuGet‑paket krävs utöver `Aspose.Words`.

## Vad handledningen täcker

* Skapa ett tomt `Document` och en `DocumentBuilder`.
* Infoga en **group shape** som fungerar som en behållare.
* Lägga till en **rectangle shape** i behållaren.
* Spara dokumentet till disk.
* Utöka mönstret till andra formtyper.

Du kommer att se det kompletta, körbara programmet och en kort diskussion om varje stegs syfte.

## Steg 1: Ställ in projektet och importera namnrymder

Skapa ett nytt konsolprojekt och lägg till Aspose.Words‑referensen:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

I `Program.cs` importerar du de nödvändiga namnrymderna:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Dessa namnrymder ger dig åtkomst till `Document`, `DocumentBuilder` och de formrelaterade klasserna som behövs för **C# shape insertion**.

## Steg 2: Initiera dokumentet och DocumentBuilder

Det första du gör när du vill **insert shape using DocumentBuilder** är att skapa ett tomt `Document` och fästa en `DocumentBuilder` till det. Buildern erbjuder flytande metoder för att lägga till innehåll, inklusive former.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Varför detta är viktigt*: `Document` representerar hela Word‑filen i minnet. `DocumentBuilder` är det primära API‑et för att fylla i dokumentet. Utan en builder kan du inte anropa `InsertShape` eller `InsertGroupShape`.

## Steg 3: Infoga en gruppform som fungerar som en behållare

En **group shape** grupperar flera ritobjekt så att de rör sig och skalas tillsammans. Detta är användbart för sammansatta diagram eller när du vill behandla flera former som en enhet.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` returnerar ett `GroupShape`‑objekt placerat vid den aktuella markörpositionen. Du kan senare justera dess storlek, position eller rotation.

## Steg 4: Infoga en rektangel och lägg till den i gruppen

Nu lägger vi till en **rectangle shape**—en av de vanligaste formtyperna. Du kan ersätta `ShapeType.RECTANGLE` med någon annan `ShapeType` (t.ex. `ELLIPSE`, `POLYLINE`) för att skapa olika grafik.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Varför vi använder `AppendChild`*: Rektangeln skapas i dokumentets huvudstory, men vi vill att den ska tillhöra gruppen. `AppendChild` flyttar rektangeln in i gruppens interna samling, vilket säkerställer att den ärver gruppens transformationer.

Du kan också ange fyllningsfärg, linjestil eller text i rektangeln:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Dessa valfria inställningar visar hur du anpassar formens utseende.

## Steg 5: Spara dokumentet

Slutligen sparas dokumentet till disk. Metoden `Save` skriver automatiskt DOCX‑filen, inklusive alla grupperade former.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

När du öppnar den genererade filen i Microsoft Word ser du ett enda grupperat objekt som innehåller en ljusblå rektangel med etiketten “Demo”.

## Fullt, körbart exempel

Nedan är det kompletta programmet som du kan kopiera, klistra in och köra. Det innehåller alla stegen ovan plus några hjälpsamma kommentarer.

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

### Förväntat resultat

När programmet körs skapas `GroupShape.docx`. När filen öppnas visas:

* Ett enda **group shape** som innehåller en **rectangle shape**.
* Rektangeln är 100 pt × 50 pt, fylld med ljusblå, med en mörkblå kantlinje och texten “Demo”.
* Gruppen kan väljas som helhet och skalas eller roteras, vilket påverkar rektangeln enhetligt.

## Utöka mönstret

### Lägg till fler former

Du kan lägga till ytterligare former (t.ex. `ShapeType.Ellipse`) till samma `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Ändra gruppens positionering

Efter att ha lagt till alla underformer kan du vilja flytta hela gruppen:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Använda andra formtyper

Aspose.Words stöder många `ShapeType`‑värden, såsom `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Ersätt `ShapeType.Rectangle` med någon annan enum‑medlem för att få olika visuella element.

## Vanliga fallgropar och pro‑tips

| Problem | Varför det händer | Lösning |
|-------|----------------|-----|
| Former visas på fel sida | Builderns markör flyttades innan gruppen infogades | Anropa `builder.MoveToDocumentEnd()` eller sätt `builder.CurrentParagraph` innan `InsertGroupShape`. |
| Gruppen innehåller inte formen | Du anropade `InsertShape` efter gruppen men glömde `AppendChild` | Använd alltid `groupShape.AppendChild(shape)` för att fästa formen till gruppen. |
| Sparad fil är korrupt | Saknad licens leder till utvärderingsvattenmärken som trunkerar filen | Använd en giltig licens (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Slutsats

Du vet nu hur du **insert shape using DocumentBuilder** för att skapa grupperade grafik i ett Word‑dokument med C#. Den kompletta lösningen skapar ett `GroupShape`, lägger till en `Rectangle shape`, anpassar dess utseende och sparar filen. Härifrån kan du experimentera med andra formtyper, flera grupper eller dynamisk positionering för att passa dina dokumentgenereringsbehov.

---

*Nästa steg*: Utforska **group shape**‑transformationer (rotation, skalning), bädda in **pictures** i grupper, eller generera flödesschema‑liknande diagram genom att kombinera flera former. Alla dessa bygger på samma **Aspose.Words DocumentBuilder**‑grundprinciper som demonstrerats här.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man infogar form och grupperar flera former med Aspose.Words DocumentBuilder i C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Skapa gruppform i Word‑dokument med Aspose.Words för .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Infoga innehåll med DocumentBuilder i Aspose.Words för .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}