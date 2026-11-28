---
category: general
date: 2026-11-28
description: Leer hoe u een ActiveX-opdrachtknop in een Word‑document kunt invoegen
  met C#. Voeg een opdrachtknop toe, stel de knopbijschrift in en genereer een interactieve
  knop met Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: nl
lastmod: 2026-11-28
og_description: Hoe voeg je een ActiveX‑opdrachtknop in een Word‑document in met C#.
  Volg de stapsgewijze handleiding om een knop toe te voegen, de bijschrift in te
  stellen en een interactieve knop te genereren.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Hoe een ActiveX‑knop in een Word‑document in te voegen (C#) – volledige
  gids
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
title: Hoe een ActiveX‑knop in een Word‑document in te voegen (C#)
url: /nl/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een ActiveX‑knop in een Word‑document in te voegen (C#)

Als je wilt weten **hoe je ActiveX**‑besturingselementen in een Word‑bestand kunt invoegen, laat deze gids je de exacte stappen zien met Aspose.Words voor .NET. Je zult **een commandoknop toevoegen**, **de knopbijschrift instellen**, en **een interactieve knop genereren** die werkt wanneer het document wordt geopend.

Het maken van een interactieve knop in een Word‑document is handig voor formulieren, sjablonen, of elke situatie waarin eindgebruikers een macro of externe actie moeten activeren. De volgende secties leiden je door elk detail, van projectconfiguratie tot het testen van het uiteindelijke *.docx*-bestand.

## Voorwaarden

Voordat je begint, zorg dat je het volgende hebt:

- .NET 6.0 SDK of later geïnstalleerd  
- Visual Studio 2022 (of een IDE die C# ondersteunt)  
- Een geldige Aspose.Words voor .NET‑licentie (de gratis proefversie werkt voor evaluatie)  
- Basiskennis van C# en Word‑documentconcepten  

Er zijn geen extra NuGet‑pakketten vereist, behalve **Aspose.Words**.

## Stap 1: Aspose.Words in je project instellen

1. Maak een nieuw console‑project aan:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Voeg het Aspose.Words‑pakket toe:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Open het gegenereerde `Program.cs`‑bestand; je schrijft daar alle code voor de eenvoud.

> **Pro tip:** Als je een betaalde licentie hebt, roep dan `License license = new License(); license.SetLicense("Aspose.Words.lic");` aan het begin van `Main` aan om evaluatiewatermerken te vermijden.

## Stap 2: Een nieuw leeg document maken

Het eerste deel van **hoe je ActiveX** invoegt, is een `Document`‑object om mee te werken.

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

`DocumentBuilder` positioneert de cursor, voegt tekst, afbeeldingen en, belangrijk voor ons, ActiveX‑besturingselementen in.

## Stap 3: Commandoknop toevoegen (de “add command button” stap)

ActiveX‑besturingselementen worden ingevoegd via de `InsertForms2OleControl`‑methode. Hier plaatsen we een **commandoknop** op een specifieke locatie op de pagina.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

De enum‑waarde `OleControlType.CommandButton` vertelt Aspose.Words om een knop te maken die klik‑events kan afgeven wanneer het document in Word wordt geopend.

## Stap 4: Knopbijschrift instellen (de “set button caption” stap)

Een knop zonder label is verwarrend. Gebruik de `Caption`‑eigenschap om de tekst te definiëren die gebruikers zien.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Je kunt ook andere visuele eigenschappen aanpassen, zoals `ForeColor`, `BackColor` of `Font`. Deze eigenschappen maken deel uit van de `Forms2OleControl`‑klasse en gedragen zich als standaard WinForms‑besturingselementen.

## Stap 5: Het document met de knop opslaan

Nu de knop is geconfigureerd, sla je het document op schijf op.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Wanneer je `CommandButton.docx` opent in Microsoft Word, zie je een klikbare knop met het label **Click Me!**. Als macro‑beveiliging dit toestaat, zal het klikken op de knop de standaardactie activeren (die je later kunt koppelen aan een VBA‑macro).

## Stap 6: Interactieve knop genereren – het resultaat testen

1. Open het opgeslagen bestand in Microsoft Word.  
2. Als de **Design Mode** uitgeschakeld is, zie je een normale knop die kan worden aangeklikt.  
3. Schakel over naar **Design Mode** (Developer → Design Mode) om de eigenschappen te bewerken of een macro toe te wijzen.

> **Waarom dit werkt:** Het ActiveX‑besturingselement wordt opgeslagen als een OLE‑object binnen het *.docx*-pakket. Word interpreteert de OLE‑gegevens en rendert het besturingselement tijdens runtime, waardoor je een live, interactief UI‑element krijgt.

## Veelvoorkomende valkuilen bij het leren invoegen van ActiveX

| Symptoom | Oorzaak | Oplossing |
|----------|---------|-----------|
| Knop verschijnt niet in Word | Rechthoekcoördinaten liggen buiten de paginamarges | Gebruik `builder.PageSetup` om paginadimensies op te halen en houd de rechthoek binnen deze grenzen |
| Bijschrift is leeg | `Caption`‑eigenschap ingesteld na het opslaan van het document | Stel `Caption` altijd **voor** het aanroepen van `doc.Save` in |
| Beveiligingswaarschuwing bij openen | Word macro/ActiveX‑beveiligingsinstellingen | Instrueer gebruikers om ActiveX‑besturingselementen in te schakelen voor de locatie van het document, of onderteken het document digitaal |
| Besturingselement ziet er vervormd uit | Onjuiste breedte/hoogte‑verhouding | Pas de `RectangleF`‑waarden aan om een juiste beeldverhouding te behouden (bijv. 120 × 30 punten) |

## Volledige broncode – woorddocumentknop in één bestand

Hieronder staat het volledige, uitvoerbare programma dat **hoe je ActiveX** invoegt, **een commandoknop toevoegt**, **het knopbijschrift instelt**, en **een interactieve knop genereert**. Sla het op als `Program.cs` en voer `dotnet run` uit.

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

**Verwachte output:** Na het uitvoeren van het programma, drukt de console het bestandspad af, en het openen van het gegenereerde `CommandButton.docx` toont een knop met het label **Click Me!** die 100 pt van de linker- en bovenrand van de pagina is gepositioneerd.

## Breid de oplossing uit – volgende stappen

Nu je weet **hoe je ActiveX** invoegt en een werkend **voorbeeld voor het maken van een woorddocumentknop** hebt, kun je verkennen:

- **Een VBA‑macro toewijzen** aan de knop (`commandButton.OnClick = "MyMacro"` via de macro‑editor van Word)  
- **Andere ActiveX‑besturingselementen toevoegen** zoals `CheckBox`, `ComboBox` of `TextBox` (wijzig de `OleControlType`‑enum)  
- **De knop stylen**


## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Hoe een ActiveX‑knop toe te voegen in een Word‑document met Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Word‑document maken met ActiveX‑knop – C#‑gids](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}