---
category: general
date: 2026-11-28
description: Leer hoe u ActiveX‑besturingselementen toevoegt in C#—voeg een ActiveX‑besturingselement
  in, voeg een opdrachtknop toe en sla het document op als DOCX. Stapsgewijze handleiding
  voor interactieve Word‑bestanden.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: nl
lastmod: 2026-11-28
og_description: Hoe ActiveX-besturingselementen toe te voegen in C# — ActiveX-besturingselement
  invoegen, een opdrachtknop toevoegen en het document opslaan als DOCX. Volg deze
  volledige gids voor interactieve Word‑bestanden.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Hoe ActiveX‑besturingselementen toe te voegen aan een Word‑document met
  C#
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
title: Hoe ActiveX‑besturingselementen toe te voegen aan een Word‑document met C#
url: /nl/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe ActiveX‑besturingselementen toe te voegen aan een Word‑document met C#

Als je **hoe je activex moet toevoegen** aan een Microsoft Word‑bestand, laat deze gids je de exacte stappen zien. Je ziet hoe je een ActiveX‑besturingselement invoegt, een opdrachtknop toevoegt en uiteindelijk **document opslaat als docx** zonder de IDE te verlaten.

Een interactieve knop aan een Word‑document toevoegen is een veelvoorkomende eis wanneer je wilt dat gebruikers macro's of externe processen direct vanuit het bestand activeren. In de onderstaande secties behandelen we alles wat je nodig hebt — inclusief vereisten, een volledige code‑listing en tips voor het omgaan met randgevallen.

## Vereisten

Voordat je begint, zorg dat je het volgende hebt:

* .NET 6.0 of later (het voorbeeld werkt met .NET Core en .NET Framework)
* Een licentie voor **Aspose.Words for .NET** (de gratis proefversie werkt voor evaluatie)
* Visual Studio 2022 of een andere C#‑compatibele editor
* Basiskennis van C# en het Word‑objectmodel

> **Pro tip:** Installeer het Aspose.Words‑NuGet‑pakket met `dotnet add package Aspose.Words` om handmatig DLL‑beheer te vermijden.

## Stap 1: Het project opzetten en namespaces importeren

Maak een nieuwe console‑applicatie en voeg de benodigde `using`‑directieven toe. Deze stap bereidt de omgeving voor om met Word‑documenten te werken.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

De `Aspose.Words`‑namespace biedt de klassen `Document`, `DocumentBuilder` en `Forms2OleControl` die we gebruiken om **activex‑besturingselement in te voegen**.

## Stap 2: Een leeg Word‑document maken

De eerste uitvoerbare regel in de tutorial maakt een nieuw, leeg documentobject. Dit object vertegenwoordigt het volledige `.docx`‑bestand in het geheugen.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Een verse `Document` maken zorgt ervoor dat er geen verborgen opmaak interfereert met het ActiveX‑besturingselement dat later wordt toegevoegd.

## Stap 3: Een DocumentBuilder initialiseren

`DocumentBuilder` is de fluente API van Aspose.Words voor het invoegen van inhoud. Het initialiseren koppelt de builder aan het document dat we zojuist hebben aangemaakt.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Met een builder kunnen we de cursor positioneren, alinea’s toevoegen en, het belangrijkste, **interactieve knoppen toevoegen**.

## Stap 4: Een ActiveX‑opdrachtknop invoegen

Nu voegen we daadwerkelijk **opdrachtknop toe** — het ActiveX‑besturingselement dat verschijnt als een klikbare knop in Word. De methode `InsertForms2OleControl` retourneert een `Forms2OleControl`‑object dat we kunnen configureren.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

De enum‑waarde `Forms2OleControlType.CommandButton` vertelt Aspose.Words om een standaard Windows‑opdrachtknop te maken. Als je een ander besturingselement nodig hebt (bijv. een selectievakje), vervang je de enum dienovereenkomstig.

### Waarom Forms2OleControl gebruiken?

* **Compatibiliteit** – ActiveX‑besturingselementen worden volledig ondersteund door Microsoft Word op Windows.
* **Interactiviteit** – Gebruikers kunnen op de knop klikken om een macro uit te voeren, een URL te openen of een COM‑object te activeren.
* **Portabiliteit** – Het besturingselement wordt opgeslagen binnen het `.docx`‑pakket, zodat het bestand een enkel, zelf‑voorzienend document blijft.

## Stap 5: De bijschrift van de knop instellen

Een knop zonder tekst is verwarrend. De methode `SetCaption` definieert het label dat de eindgebruiker ziet.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Je kunt ook andere eigenschappen aanpassen, zoals grootte, lettertype of macro‑naam. Voor een snelle demo is het bijschrift “Click Me” voldoende.

## Stap 6: Het document opslaan als een DOCX‑bestand

Tot slot **opslaan document als docx**. De `Save`‑methode schrijft de in‑memory‑representatie naar schijf en embedt het ActiveX‑besturingselement in het bestand.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Het bestand `ActiveXExample.docx` bevat nu een interactieve knop die werkt in Microsoft Word (alleen Windows). Het openen van het bestand in Word toont een klikbare **interactieve knop toevoegen**.

> **Opmerking:** Als je het gegenereerde bestand opent op macOS of in Office Online, wordt het ActiveX‑besturingselement uitgeschakeld omdat die platformen ActiveX niet ondersteunen.

## Volledig, uitvoerbaar voorbeeld

Alle onderdelen samengevoegd, hier is een compleet programma dat je kunt kopiëren, plakken en uitvoeren:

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

### Verwachte uitvoer

Het uitvoeren van het programma geeft:

```
Document created successfully: ActiveXExample.docx
```

Wanneer je `ActiveXExample.docx` opent in Microsoft Word (Windows), zie je een knop met het label **Click Me**. Standaard doet klikken niets omdat er geen macro is gekoppeld, maar het besturingselement is volledig functioneel en kan later aan een VBA‑macro worden gekoppeld.

## Veelvoorkomende variaties en randgevallen

| Scenario | Hoe je het aanpakt |
|----------|--------------------|
| **Een macro aan de knop toevoegen** | Na het invoegen van het besturingselement, gebruik je het Word‑objectmodel (`Microsoft.Office.Interop.Word`) om een macro‑naam toe te wijzen via `commandButton.MacroName = "MyMacro"` (vereist COM‑interop). |
| **Knopgrootte wijzigen** | Roep `commandButton.SetSize(width, height)` aan waarbij breedte en hoogte in punten worden opgegeven. |
| **Andere ActiveX‑typen invoegen** | Vervang `Forms2OleControlType.CommandButton` door `Forms2OleControlType.CheckBox`, `ComboBox`, enz. |
| **Doelplatformen buiten Windows** | ActiveX is Windows‑only; overweeg content controls (`InsertContentControl`) voor cross‑platform interactiviteit. |
| **Meerdere knoppen in één document** | Herhaal stappen 3‑5 voor elke knop, en verplaats de cursor van de builder naar behoefte (`builder.Writeln();`). |

## Pro‑tips voor een robuuste implementatie

* **Objecten vrijgeven** – Plaats `Document` en `DocumentBuilder` in `using`‑blokken als je binnen een grotere applicatie werkt om onbeheerste resources snel vrij te geven.
* **Versie‑compatibiliteit** – Aspose.Words 24.10+ ondersteunt volledig het invoegen van ActiveX. Oudere versies kunnen een andere API‑aanroep vereisen.
* **Testen** – Test het gegenereerde DOCX altijd op de beoogde Word‑versie, want beveiligingsinstellingen kunnen ActiveX‑besturingselementen standaard blokkeren.
* **Beveiliging** – Als je het document extern distribueert, onderteken dan de macro (indien aanwezig) en informeer gebruikers dat het bestand ActiveX‑componenten bevat.

## Conclusie

Je weet nu **hoe je activex**‑besturingselementen aan een Word‑document toevoegt met C#. De tutorial besprak het maken van een document, **activex‑besturingselement invoegen**, **opdrachtknop toevoegen**, het aanpassen van het knoppijschrift, en **document opslaan als docx**. Met de volledige, uitvoerbare code kun je interactieve Word‑bestanden bouwen voor interne tools, rapporten of gegevensinvoervelden.

### Volgende stappen

* Verken **interactieve knop**‑gebeurtenissen door een VBA‑macro te koppelen.
* Vervang de opdrachtknop door andere ActiveX‑typen, zoals **activex‑besturingselement invoegen** → `Forms2OleControlType.CheckBox`.
* Combineer ActiveX‑besturingselementen met **Aspose.Words**‑content controls voor rijkere gebruikerservaringen.
* Bekijk de Aspose.Words‑documentatie over [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) voor diepere aanpassingen.

Voel je vrij om met de code te experimenteren, deze aan je eigen workflow aan te passen en je resultaten te delen in de reacties!


## Wat moet je hierna leren?


De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids zijn gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}