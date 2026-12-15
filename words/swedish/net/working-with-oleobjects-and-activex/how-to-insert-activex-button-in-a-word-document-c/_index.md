---
category: general
date: 2026-11-28
description: Lär dig hur du infogar en ActiveX‑kommandoknapp i ett Word‑dokument med
  C#. Lägg till en kommandoknapp, ange knappens rubrik och skapa en interaktiv knapp
  med Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: sv
lastmod: 2026-11-28
og_description: Hur man infogar en ActiveX‑kommandoknapp i ett Word‑dokument med C#.
  Följ den steg‑för‑steg‑guiden för att lägga till en knapp, sätta dess rubrik och
  skapa en interaktiv knapp.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Hur man infogar en ActiveX‑knapp i ett Word‑dokument (C#) – komplett guide
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Hur man infogar en ActiveX‑knapp i ett Word‑dokument (C#)
url: /sv/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man infogar en ActiveX‑knapp i ett Word‑dokument (C#)

Om du behöver veta **hur man infogar ActiveX**‑kontroller i en Word‑fil, visar den här guiden de exakta stegen med Aspose.Words för .NET. Du kommer att **lägga till en kommandoknapp**, **sätta knappens rubrik** och **generera en interaktiv knapp** som fungerar när dokumentet öppnas.

Att skapa en interaktiv knapp i ett Word‑dokument är användbart för formulär, mallar eller någon situation där slutanvändare måste utlösa ett makro eller en extern åtgärd. Följande avsnitt guidar dig genom varje detalj, från projektinställning till testning av den färdiga *.docx*-filen.

## Förutsättningar

Innan du börjar, se till att du har:

- .NET 6.0 SDK eller senare installerat  
- Visual Studio 2022 (eller någon IDE som stödjer C#)  
- En aktiv Aspose.Words för .NET‑licens (gratis provversion fungerar för utvärdering)  
- Grundläggande kunskap om C# och Word‑dokumentkoncept  

Inga ytterligare NuGet‑paket krävs utöver **Aspose.Words**.

## Steg 1: Ställ in Aspose.Words i ditt projekt

1. Skapa ett nytt konsolprojekt:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Lägg till Aspose.Words‑paketet:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Öppna den genererade `Program.cs`‑filen; du kommer att skriva all kod där för enkelhetens skull.

> **Proffstips:** Om du har en betald licens, anropa `License license = new License(); license.SetLicense("Aspose.Words.lic");` i början av `Main` för att undvika utvärderingsvattenstämplar.

## Steg 2: Skapa ett nytt tomt dokument

Den första delen av **hur man infogar ActiveX** är att ha ett `Document`‑objekt att arbeta med.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` placerar markören, infogar text, bilder och, viktigast för oss, ActiveX‑kontroller.

## Steg 3: Lägg till kommandoknapp (steg “lägg till kommandoknapp”)

ActiveX‑kontroller infogas via metoden `InsertForms2OleControl`. Här placerar vi en **kommandoknapp** på en specifik plats på sidan.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton`‑enumvärdet instruerar Aspose.Words att skapa en knapp som kan utlösa klick‑händelser när dokumentet öppnas i Word.

## Steg 4: Sätt knappens rubrik (steg “sätt knappens rubrik”)

En knapp utan etikett är förvirrande. Använd egenskapen `Caption` för att definiera den text som användarna ser.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Du kan också justera andra visuella egenskaper såsom `ForeColor`, `BackColor` eller `Font`. Dessa egenskaper är en del av klassen `Forms2OleControl` och beter sig som standard‑WinForms‑kontroller.

## Steg 5: Spara dokumentet som innehåller knappen

Nu när knappen är konfigurerad, spara dokumentet till disk.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

När du öppnar `CommandButton.docx` i Microsoft Word kommer du att se en klickbar knapp med etiketten **Click Me!**. Om makrosäkerheten tillåter, kommer ett klick på knappen att utlösa standardåtgärden (som du senare kan binda till ett VBA‑makro).

## Steg 6: Generera interaktiv knapp – testa resultatet

1. Öppna den sparade filen i Microsoft Word.  
2. Om **Design Mode** är avstängd, ser du en normal knapp som kan klickas.  
3. Växla till **Design Mode** (Developer → Design Mode) för att redigera dess egenskaper eller tilldela ett makro.

> **Varför detta fungerar:** ActiveX‑kontrollen lagras som ett OLE‑objekt i *.docx*-paketet. Word tolkar OLE‑data och renderar kontrollen vid körning, vilket ger dig ett levande, interaktivt UI‑element.

## Vanliga fallgropar när du lär dig hur man infogar ActiveX

| Symptom | Orsak | Lösning |
|---------|-------|---------|
| Knappen visas inte i Word | Rektangelkoordinaterna ligger utanför sidmarginalerna | Använd `builder.PageSetup` för att hämta sidans dimensioner och håll rektangeln inom dem |
| Rubriken är tom | `Caption`‑egenskapen satt efter att dokumentet sparats | Sätt alltid `Caption` **innan** du anropar `doc.Save` |
| Säkerhetsvarning vid öppning | Word makro/ActiveX‑säkerhetsinställningar | Instruera användare att aktivera ActiveX‑kontroller för dokumentets plats, eller signera dokumentet digitalt |
| Kontrollen ser förvrängd ut | Fel bredd‑/höjdförhållande | Justera `RectangleF`‑värden för att behålla ett korrekt bildförhållande (t.ex. 120 × 30 punkter) |

## Komplett källkod – skapa Word‑dokumentknapp i en fil

Nedan är det fullständiga, körbara programmet som demonstrerar **hur man infogar ActiveX**, **lägger till kommandoknapp**, **sätter knappens rubrik** och **genererar en interaktiv knapp**. Spara det som `Program.cs` och kör `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Förväntad output:** Efter att programmet har körts skriver konsolen ut filsökvägen, och när du öppnar den genererade `CommandButton.docx` visas en knapp med etiketten **Click Me!** placerad 100 pt från vänster- och överkanten av sidan.

## Utöka lösningen – nästa steg

Nu när du vet **hur man infogar ActiveX** och har ett fungerande exempel på **skapa Word‑dokumentknapp**, kan du utforska:

- **Tilldela ett VBA‑makro** till knappen (`commandButton.OnClick = "MyMacro"` via Words makroredigerare)  
- **Lägga till andra ActiveX‑kontroller** som `CheckBox`, `ComboBox` eller `TextBox` (ändra `OleControlType`‑enum)  
- **Styla knappen**

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstreras i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man lägger till en ActiveX‑knapp i ett Word‑dokument med Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Skapa Word‑dokument med ActiveX‑knapp – C#‑guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}