---
category: general
date: 2026-12-01
description: Voeg een opdrachtknop toe aan een document met ActiveX. Leer hoe je een
  interactieve knop toevoegt, de knoptekst instelt en een ActiveX‑besturingselement
  toevoegt in enkele stappen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: nl
lastmod: 2026-12-01
og_description: Voeg opdrachtknop in met ActiveX‑besturingselementen. Deze gids laat
  zien hoe je een interactieve knop toevoegt, de knoptekst instelt en snel een ActiveX‑besturingselement
  toevoegt.
og_image_alt: Diagram of a document with an inserted command button
og_title: Opdrachtknop invoegen met ActiveX – stapsgewijze handleiding
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Opdrachtknop invoegen in een document met ActiveX‑besturingselementen
url: /nl/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Commandknop invoegen in een document met ActiveX‑besturingselementen

Als je een **commandknop invoegen** in een document moet, laat deze tutorial het volledige proces zien. Je ziet hoe je een interactieve knop toevoegt, de bijschrift instelt, en het ActiveX‑besturingselement insluit met slechts een paar regels code.

Veel ontwikkelaars vragen zich af **hoe je knop** objecten toevoegt aan een Word‑achtige lay-out zonder de volledige UI te openen. Aan het einde van deze gids heb je een herbruikbare snippet die werkt met elke OLE‑bewuste builder‑bibliotheek, en begrijp je de valkuilen van grootte, positionering en bijschriftafhandeling.

## Vereisten

* Een .NET‑project dat richt op .NET 6 of hoger (de code werkt ook op .NET Framework 4.8).  
* Een referentie naar de document‑building bibliotheek die `builder.insertForms2OleControl` blootlegt.  
* Basiskennis van C# en OLE/ActiveX‑concepten.

Er zijn geen extra NuGet‑pakketten vereist, behalve de builder‑bibliotheek zelf.

## Commandknop invoegen met de document‑builder

De eerste stap is het aanroepen van de `insertForms2OleControl`‑methode van de builder. Deze methode maakt een OLE‑besturingselement van het type **CommandButton** aan en retourneert een `Forms2OleControl`‑instantie die je verder kunt configureren.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Waarom dit werkt:**  
`InsertForms2OleControl` registreert het besturingselement als een OLE‑object, dat het host‑document behandelt als elk ander ingebed element. De methode retourneert een sterk getypeerde wrapper (`Forms2OleControl`) die eigenschappen blootlegt zoals `Caption`, `Enabled` en event‑hooks.

## Interactieve knop toevoegen aan de lay-out

Nadat het besturingselement in het document bestaat, wil je het misschien visueel onderscheiden of extra UI‑gedrag toevoegen. De builder biedt doorgaans methoden om eigenschappen direct op het geretourneerde object in te stellen.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro tip:** Wanneer je van plan bent het document te distribueren naar gebruikers die mogelijk verschillende scherm‑DPI‑instellingen hebben, geef dan de voorkeur aan punt‑eenheden (zoals getoond) boven pixelwaarden. Dit zorgt ervoor dat de knop correct schaalt over apparaten.

## Knoptekst (bijschrift) instellen

Een van de meest voorkomende eisen is om **knoptekst in te stellen** zodat gebruikers weten wat het besturingselement doet. De `Caption`‑eigenschap bepaalt het zichtbare label op de CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Als je later de bijschrift moet wijzigen op basis van runtime‑condities, wijs dan eenvoudig een nieuwe string toe aan `Caption`. De wijziging wordt bewaard in de OLE‑stroom, zodat het document de nieuwe tekst weergeeft de volgende keer dat het wordt geopend.

## ActiveX‑besturingselement toevoegen – laatste overwegingen

Wanneer je **activex‑besturingselement** objecten **toevoegt**, houd dan het volgende in gedachten:

| Overweging                | Aanbeveling                                            |
|---------------------------|--------------------------------------------------------|
| Beveiligingsinstellingen | Zorg ervoor dat de host‑applicatie het ActiveX‑besturingselement vertrouwt. |
| Compatibiliteit          | Test op de laagste Office‑versie die je wilt ondersteunen. |
| Event‑afhandeling        | De meeste builders laten je VBA‑ of .NET‑events binden na invoegen. |
| Serialisatie              | Sla het document op na elke wijziging om gegevensverlies te voorkomen. |

Hieronder staat een compacte versie die alle stappen combineert in één methode die je door je hele project heen kunt hergebruiken:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Hoe je knop toevoegt** met behulp van de helper:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Het uitvoeren van het programma maakt een document aan dat een volledig functionele CommandButton bevat, klaar voor gebruikersinteractie.

## Verwachte output

Wanneer je het gegenereerde document opent in een compatibele host (bijv. Microsoft Word), zou je moeten zien:

* Een rechthoekige knop gepositioneerd 200 pt vanaf de linkerrand en 100 pt vanaf de bovenzijde.  
* De grootte van de knop is 150 pt × 50 pt.  
* Het label toont **Click Me** (of welke bijschrift je ook hebt opgegeven).  

Klikken op de knop zal de standaardactie activeren (meestal een macro‑placeholder) tenzij je aangepaste event‑code koppelt.

## Veelvoorkomende valkuilen en hoe ze te vermijden

| Symptoom                              | Oorzaak                              | Oplossing |
|---------------------------------------|--------------------------------------|-----------|
| Knop verschijnt als een lege doos     | Host‑applicatie blokkeert ActiveX    | Pas beveiligingsinstellingen aan of onderteken het besturingselement. |
| Bijschrift wordt niet weergegeven     | Verkeerde eigenschap (`Text` vs `Caption`) | Gebruik `Caption` voor CommandButton‑besturingselementen. |
| Knop is verkeerd uitgelijnd           | Mixen van pixel‑ en punt‑eenheden    | Gebruik alleen punten; de builder verwacht punten. |

## Volgende stappen

* **Interactieve knop** acties toevoegen door het besturingselement te koppelen aan een VBA‑macro of een .NET‑event‑handler.  
* Andere ActiveX‑besturingselementen verkennen (bijv. `CheckBox`, `ComboBox`) met hetzelfde `InsertForms2OleControl`‑patroon.  
* Als je **interactieve knop** over meerdere pagina's moet **toevoegen**, verpak dan de invoeglogica in een hulpprogrammaklasse zoals hierboven getoond.

---

### Conclusie

Je weet nu hoe je een **command button** in een document **invoegt**, **interactieve knop**‑functies **toevoegt**, **knoptekst** **instelt**, en correct een **activex‑besturingselement** **toevoegt** met een eenvoudige C#‑snippet. Experimenteer met verschillende groottes, bijschriften en event‑bindings om de knop af te stemmen op de workflow van je applicatie.

Veel programmeerplezier, en voel je vrij om je variaties te delen in de reacties!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stapsgewijze uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}