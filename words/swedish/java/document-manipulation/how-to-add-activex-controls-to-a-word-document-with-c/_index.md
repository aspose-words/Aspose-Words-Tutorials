---
category: general
date: 2026-11-28
description: Lär dig hur du lägger till ActiveX‑kontroller i C# — infoga ActiveX‑kontroll,
  lägga till kommandoknapp och spara dokumentet som DOCX. Steg‑för‑steg‑guide för
  interaktiva Word‑filer.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: sv
lastmod: 2026-11-28
og_description: Hur man lägger till ActiveX‑kontroller i C#—infoga ActiveX‑kontroll,
  lägga till kommandoknapp och spara dokumentet som DOCX. Följ den här kompletta guiden
  för interaktiva Word‑filer.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Hur man lägger till ActiveX‑kontroller i ett Word‑dokument med C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Hur man lägger till ActiveX‑kontroller i ett Word‑dokument med C#
url: /sv/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man lägger till ActiveX‑kontroller i ett Word‑dokument med C#

Om du behöver **how to add activex** till en Microsoft Word‑fil visar den här guiden de exakta stegen. Du får se hur du infogar en ActiveX‑kontroll, lägger till en kommandoknapp och slutligen **save document as docx** utan att lämna IDE:n.

Att lägga till en interaktiv knapp i ett Word‑dokument är ett vanligt krav när du vill att användare ska kunna trigga makron eller externa processer direkt från filen. I avsnitten nedan täcker vi allt du behöver – inklusive förutsättningar, en komplett kodlista och tips för att hantera kantfall.

## Förutsättningar

Innan du börjar, se till att du har:

* .NET 6.0 eller senare (exemplet fungerar med .NET Core och .NET Framework)
* En licens för **Aspose.Words for .NET** (gratis provversion fungerar för utvärdering)
* Visual Studio 2022 eller någon C#‑kompatibel editor
* Grundläggande kunskap om C# och Word‑objektmodellen

> **Pro tip:** Installera Aspose.Words NuGet‑paketet med `dotnet add package Aspose.Words` för att undvika manuell DLL‑hantering.

## Steg 1: Skapa projektet och importera namnrymder

Skapa en ny konsolapplikation och lägg till de nödvändiga `using`‑direktiven. Detta steg förbereder miljön för att arbeta med Word‑dokument.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words`‑namnrymden tillhandahåller klasserna `Document`, `DocumentBuilder` och `Forms2OleControl` som vi kommer att använda för att **insert activex control**.

## Steg 2: Skapa ett tomt Word‑dokument

Den första handlingsbara raden i handledningen skapar ett nytt, tomt dokumentobjekt. Detta objekt representerar hela `.docx`‑filen i minnet.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Att skapa ett färskt `Document` säkerställer att ingen dold formatering stör den ActiveX‑kontroll vi kommer att lägga till senare.

## Steg 3: Initiera en DocumentBuilder

`DocumentBuilder` är Aspose.Words fluent‑API för att infoga innehåll. Genom att initiera den knyts byggaren till det dokument vi just skapade.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Med en byggare kan vi positionera markören, lägga till stycken och, viktigast av allt, **add interactive button**‑element.

## Steg 4: Infoga en ActiveX‑kommandoknapp

Nu **add command button** – ActiveX‑kontrollen som visas som en klickbar knapp i Word. Metoden `InsertForms2OleControl` returnerar ett `Forms2OleControl`‑objekt som vi kan konfigurera.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Enum‑värdet `Forms2OleControlType.CommandButton` talar om för Aspose.Words att skapa en standard Windows‑kommandoknapp. Om du behöver en annan kontroll (t.ex. en kryssruta) ersätter du enum‑värdet därefter.

### Varför använda Forms2OleControl?

* **Kompatibilitet** – ActiveX‑kontroller stöds fullt ut av Microsoft Word på Windows.
* **Interaktivitet** – Användare kan klicka på knappen för att köra ett makro, starta en URL eller exekvera ett COM‑objekt.
* **Portabilitet** – Kontrollen lagras i `.docx`‑paketet, så filen förblir ett enda, självständigt dokument.

## Steg 5: Konfigurera knappens rubrik

En knapp utan text är förvirrande. Metoden `SetCaption` definierar den etikett som slutanvändaren ser.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Du kan också justera andra egenskaper som storlek, teckensnitt eller makronamn. För en snabb demo räcker rubriken “Click Me”.

## Steg 6: Spara dokumentet som en DOCX‑fil

Till sist **save document as docx**. Metoden `Save` skriver den minnesbaserade representationen till disk och bäddar in ActiveX‑kontrollen i filen.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Filen `ActiveXExample.docx` innehåller nu en interaktiv knapp som fungerar i Microsoft Word (endast Windows). När du öppnar filen i Word visas en klickbar **add interactive button**.

> **Note:** Om du öppnar den genererade filen på macOS eller i Office Online kommer ActiveX‑kontrollen att visas inaktiverad eftersom dessa plattformar inte stödjer ActiveX.

## Fullt, körbart exempel

När alla bitar sätts ihop får du ett komplett program som du kan kopiera, klistra in och köra:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Förväntad output

När programmet körs skrivs följande ut:

```
Document created successfully: ActiveXExample.docx
```

När du öppnar `ActiveXExample.docx` i Microsoft Word (Windows) ser du en knapp med etiketten **Click Me**. Att klicka på den gör ingenting som standard eftersom inget makro är kopplat, men kontrollen är fullt funktionell och kan senare kopplas till ett VBA‑makro.

## Vanliga variationer och kantfall

| Scenario | Hur man hanterar det |
|----------|----------------------|
| **Lägg till ett makro på knappen** | Efter att kontrollen har infogats, använd Word‑objektmodellen (`Microsoft.Office.Interop.Word`) för att tilldela ett makronamn via `commandButton.MacroName = "MyMacro"` (kräver COM‑interop). |
| **Ändra knappens storlek** | Anropa `commandButton.SetSize(width, height)` där bredd och höjd mäts i punkter. |
| **Infoga andra ActiveX‑typer** | Ersätt `Forms2OleControlType.CommandButton` med `Forms2OleControlType.CheckBox`, `ComboBox` osv. |
| **Målsätt icke‑Windows‑plattformar** | ActiveX är Windows‑endast; överväg att använda innehållskontroller (`InsertContentControl`) för plattformsoberoende interaktivitet. |
| **Flera knappar i ett dokument** | Upprepa steg 3‑5 för varje knapp och flytta byggarens markör vid behov (`builder.Writeln();`). |

## Pro‑tips för en robust implementation

* **Dispose‑objekt** – Wrappa `Document` och `DocumentBuilder` i `using`‑satser om du arbetar i en större applikation för att snabbt frigöra ohanterade resurser.
* **Version‑kompatibilitet** – Aspose.Words 24.10+ stödjer fullt ut infogning av ActiveX. Äldre versioner kan kräva ett annat API‑anrop.
* **Testning** – Testa alltid den genererade DOCX‑filen på den mål‑Word‑versionen eftersom säkerhetsinställningar kan blockera ActiveX‑kontroller som standard.
* **Säkerhet** – Om du distribuerar dokumentet externt, signera makrot (om något) och informera användarna om att filen innehåller ActiveX‑komponenter.

## Slutsats

Du vet nu **how to add activex**‑kontroller till ett Word‑dokument med C#. Handledningen täckte skapandet av ett dokument, **insert activex control**, **add command button**, anpassning av knappens rubrik och **save document as docx**. Med den kompletta, körbara koden kan du börja bygga interaktiva Word‑filer för interna verktyg, rapporter eller datainmatningsformulär.

### Nästa steg

* Utforska **add interactive button**‑händelser genom att länka ett VBA‑makro.
* Ersätt kommandoknappen med andra ActiveX‑typer såsom **insert activex control** → `Forms2OleControlType.CheckBox`.
* Kombinera ActiveX‑kontroller med **Aspose.Words**‑innehållskontroller för rikare användarupplevelser.
* Granska Aspose.Words‑dokumentationen om [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) för djupare anpassning.

Känn dig fri att experimentera med koden, anpassa den till ditt eget arbetsflöde och dela dina resultat i kommentarerna!

## Vad bör du lära dig härnäst?

De följande handledningarna täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}