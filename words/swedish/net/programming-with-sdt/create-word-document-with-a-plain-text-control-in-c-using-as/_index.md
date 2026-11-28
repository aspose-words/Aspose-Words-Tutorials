---
category: general
date: 2026-11-28
description: Skapa ett Word‑dokument med en vanlig textkontroll snabbt. Lär dig steg
  för steg hur du infogar en vanlig text‑SDT i en Word‑fil med Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: sv
lastmod: 2026-11-28
og_description: Skapa Word-dokument med en vanlig textkontroll i C#. Följ den här
  kompletta guiden för att lägga till strukturerade dokumenttaggar med Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Skapa Word-dokument med en vanlig textkontroll – C#‑guide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Skapa Word-dokument med en vanlig textkontroll i C# med Aspose.Words
url: /sv/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa Word-dokument med en plain‑text control i C# med Aspose.Words

Om du behöver **skapa Word-dokument** som innehåller interaktiva fält, visar den här guiden hur du **infogar plain text control** (en Structured Document Tag, eller SDT) med Aspose.Words‑biblioteket. I slutet av tutorialen har du en fullt fungerande `.docx`‑fil med en namngiven plain‑text‑innehållskontroll redo för användarinmatning.

Att skapa ett Word-dokument med en kontroll är ett vanligt krav för kontrakt, formulär och datainsamlingsmallar. Stegen nedan täcker projektuppsättning, kodförklaring och valfria variationer så att du kan anpassa lösningen till dina egna scenarier.

---

## Vad du behöver

- .NET 6.0 SDK eller senare (koden fungerar även med .NET Framework 4.7+)
- Visual Studio 2022 (eller någon C#‑IDE)
- Aspose.Words för .NET 23.11 eller nyare – du kan få en gratis provversion eller en licensierad kopia från [Aspose website](https://products.aspose.com/words/net/).
- Grundläggande kunskap om C# och konceptet Structured Document Tags (SDT).

---

## Steg 1: Skapa ett nytt konsolprojekt

Börja med att skapa en ny konsolapplikation. Detta isolerar exemplet och gör det enkelt att köra.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

`dotnet add package`‑kommandot hämtar det senaste Aspose.Words‑NuGet‑paketet och säkerställer att du har de API:er som krävs för att **skapa Word-dokument**.

---

## Steg 2: Skriv det kompletta C#‑programmet

Skapa en fil med namnet `Program.cs` (eller ersätt den automatiskt genererade) med följande innehåll. Koden är självständig, så du kan kopiera‑klistra in den i ditt projekt och köra den omedelbart.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Varför varje del är viktig

| Rad | Anledning |
|------|------------|
| `new Document()` | Börjar med en ren **skapa Word-dokument**‑canvas. |
| `new DocumentBuilder(doc)` | Tillhandahåller ett flytande API för att infoga noder utan att manuellt hantera DOM. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Detta är kärnoperationen som **infogar plain text control** i filen. |
| `sdt.Title = "CustomerName"` | Titlar används av Word för att identifiera kontrollen programatiskt och för tillgänglighet. |
| `builder.InsertNode(sdt)` | Placera kontrollen på önskad plats i dokumentflödet. |
| `builder.Writeln("Enter name here")` | Tillhandahåller en hjälpsam platshållare; du kan ersätta den med vilket standardvärde som helst. |
| `doc.Save(outputPath)` | Sparar **skapa Word-dokument**‑operationen till en `.docx`‑fil som kan öppnas i Microsoft Word eller någon kompatibel visare. |

---

## Steg 3: Kör programmet och verifiera resultatet

Kör applikationen:

```bash
dotnet run
```

Du bör se konsolutdata:

```
Word document saved to: SDT.docx
```

Öppna `SDT.docx` i Microsoft Word. Du kommer att märka en plain‑text‑innehållskontroll med titeln **CustomerName** som innehåller texten **Enter name here**. Kontrollen beter sig som en vanlig textruta men känns igen av Word som en Structured Document Tag, vilket möjliggör vidare automatisering (t.ex. databindning eller formulärinlämning).

---

## Steg 4: Valfria anpassningar

### 4.1 Ändra kontrolltypen

Om du behöver en rikare inmatning (rich text, dropdown, checkbox), ersätt `SdtType.PlainText` med ett annat enum‑värde:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Ange ett standardvärde istället för platshållartext

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Spara till andra format

Aspose.Words kan exportera till PDF, HTML och mer:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Lägg till kontrollen i ett befintligt dokument

Om du redan har en mall (`Template.docx`), ladda den istället för att skapa ett nytt `Document`:

```csharp
Document doc = new Document("Template.docx");
```

Alla efterföljande steg förblir identiska, vilket gör att du kan **infoga plain text control** i vilken förhandsexisterande Word‑fil som helst.

---

## Vanliga fallgropar och pro‑tips

- **Licensiering** – Aspose.Words fungerar i provläge med ett vattenstämpel. Använd en giltig licens innan du levererar produktionskod för att undvika vattenstämpeln och låsa upp full prestanda.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Version kompatibilitet** – API‑et som visas fungerar med Aspose.Words 23.11+. Äldre versioner kan använda andra konstruktorer; konsultera versionsnoterna om du får kompileringsfel.  
- **Trådsäkerhet** – `Document`‑objekt är inte trådsäkra. Skapa en separat instans per tråd när du genererar många dokument parallellt.  
- **Namngivningskonventioner** – Använd meningsfulla `Title`‑värden för SDT:er; Word‑panel för innehållskontroller visar dessa titlar, vilket gör efterföljande bearbetning (t.ex. kopplad utskrift) enklare.

---

## Förväntat resultat

| Fil | Beskrivning |
|------|-------------|
| `SDT.docx` | En Word‑fil som innehåller en enda plain‑text‑innehållskontroll med titeln **CustomerName** och platshållartexten **Enter name here**. |
| Konsol | Skriver ut sparvägen, vilket bekräftar att **skapa Word-dokument**‑operationen lyckades. |

Nedan är en skärmdump av det resulterande dokumentet (bilden är för illustration; den faktiska kontrollen är interaktiv).

![Skapa Word-dokument med en plain‑text control](/images/sdt-screenshot.png "Ett Word-dokument som visar en plain‑text‑innehållskontroll med titeln CustomerName")

*Bild‑alt‑text: “Skapa Word-dokument med en plain‑text control visad i Microsoft Word”.*

---

## Slutsats

Du vet nu hur du programatiskt **skapar Word-dokument** och **infogar plain text control** med Aspose.Words för .NET. Det kompletta exemplet demonstrerar projektuppsättning, de väsentliga API‑anropen och flera anpassningsalternativ som du kan bygga vidare på för verklig formulärautomatisering.

---

## Nästa steg

- Utforska andra SDT‑typer som `DropdownList` eller `DatePicker` för att bygga rikare formulär.  
- Kombinera detta tillvägagångssätt med Aspose.Pdf för att generera flerformatrapporter som delar samma datamodell.  
- Undersök Words XML‑struktur (`doc.MainDocumentPart`) om du behöver manipulera kontroller utöver hög‑nivå‑API:t.  

Känn dig fri att experimentera med koden, anpassa titlarna och integrera lösningen i större dokumentgenererings‑pipelines. Lycka till med kodningen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Skapa ett tomt Word-dokument och infoga en plain text‑innehållskontroll med Aspose.Words för .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Hur man infogar en plain text‑innehållskontroll i ett Word-dokument med Aspose.Words‑API för .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Hur man lägger till innehållskontroll och skapar Word-dokument med Aspose – Komplett](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}