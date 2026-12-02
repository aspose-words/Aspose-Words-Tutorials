---
category: general
date: 2026-12-01
description: Infoga en kommandoknapp i ett dokument med ActiveX. Lär dig hur du lägger
  till en interaktiv knapp, ställer in knapptexten och lägger till en ActiveX‑kontroll
  på några få steg.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: sv
lastmod: 2026-12-01
og_description: Infoga kommandoknapp med ActiveX‑kontroller. Den här guiden visar
  hur du lägger till en interaktiv knapp, sätter knapptexten och snabbt lägger till
  en ActiveX‑kontroll.
og_image_alt: Diagram of a document with an inserted command button
og_title: Infoga kommandoknapp med ActiveX – steg‑för‑steg‑guide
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
title: Infoga kommandoknapp i ett dokument med ActiveX‑kontroller
url: /sv/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Infoga kommandoknapp i ett dokument med ActiveX‑kontroller

Om du behöver **infoga kommandoknapp** i ett dokument visar den här handledningen hela processen. Du får se hur du lägger till en interaktiv knapp, sätter dess rubrik och bäddar in ActiveX‑kontrollen med bara några rader kod.

Många utvecklare undrar **hur man lägger till knapp**‑objekt i en Word‑liknande layout utan att öppna hela användargränssnittet. I slutet av den här guiden har du ett återanvändbart kodstycke som fungerar med vilket OLE‑medvetet byggbibliotek som helst, och du förstår fallgroparna kring storlek, positionering och rubrikhantering.

## Förutsättningar

Innan du börjar, se till att du har:

* Ett .NET‑projekt som riktar sig mot .NET 6 eller senare (koden fungerar också på .NET Framework 4.8).  
* En referens till dokument‑byggbiblioteket som exponerar `builder.insertForms2OleControl`.  
* Grundläggande kunskap om C# och OLE/ActiveX‑koncept.

Inga ytterligare NuGet‑paket krävs utöver själva byggbiblioteket.

## Infoga kommandoknapp med dokumentbyggaren

Det första steget är att anropa byggarens metod `insertForms2OleControl`. Denna metod skapar en OLE‑kontroll av typen **CommandButton** och returnerar en `Forms2OleControl`‑instans som du kan konfigurera vidare.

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

**Varför detta fungerar:**  
`InsertForms2OleControl` registrerar kontrollen som ett OLE‑objekt, vilket värddokumentet behandlar som vilket annat inbäddat element som helst. Metoden returnerar en starkt‑typad wrapper (`Forms2OleControl`) som exponerar egenskaper som `Caption`, `Enabled` och händelsekopplingar.

## Lägg till interaktiv knapp i layouten

När kontrollen finns i dokumentet kan du vilja göra den visuellt distinkt eller lägga till ytterligare UI‑beteende. Byggaren tillhandahåller vanligtvis metoder för att sätta egenskaper direkt på det returnerade objektet.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Proffstips:** När du planerar att distribuera dokumentet till användare som kan ha olika DPI‑inställningar på skärmen, föredra enheter i punkter (som visas) framför pixelvärden. Detta säkerställer att knappen skalas korrekt på olika enheter.

## Ställ in knapptext (rubrik)

Ett av de vanligaste kraven är att **ställa in knapptext** så att användarna vet vad kontrollen gör. `Caption`‑egenskapen styr den synliga etiketten på CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Om du senare behöver ändra rubriken baserat på körningsförhållanden, tilldela helt enkelt en ny sträng till `Caption`. Ändringen sparas i OLE‑strömmen, så dokumentet visar den nya texten nästa gång det öppnas.

## Lägg till ActiveX‑kontroll – slutgiltiga överväganden

När du **lägger till activex‑kontroller**, håll följande i åtanke:

| Övervägande                | Rekommendation                                            |
|----------------------------|-----------------------------------------------------------|
| Säkerhetsinställningar     | Se till att värdapplikationen litar på ActiveX‑kontrollen.   |
| Kompatibilitet             | Testa på den lägsta Office‑versionen du avser att stödja. |
| Händelsehantering          | De flesta byggare låter dig binda VBA‑ eller .NET‑händelser efter insättning. |
| Serialisering              | Spara dokumentet efter varje ändring för att undvika dataförlust. |

Nedan är en kompakt version som kombinerar alla steg i en enda metod som du kan återanvända i hela ditt projekt:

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

**Hur man lägger till knapp** med hjälp av hjälpen:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

När programmet körs skapas ett dokument som innehåller en fullt funktionell CommandButton klar för användarinteraktion.

## Förväntat resultat

När du öppnar det genererade dokumentet i en kompatibel värd (t.ex. Microsoft Word) bör du se:

* En rektangulär knapp placerad 200 pt från vänster kant och 100 pt från överkanten.  
* Knappens storlek är 150 pt × 50 pt.  
* Etiketten visar **Click Me** (eller vilken rubrik du angav).  

Att klicka på knappen kommer att utlösa dess standardåtgärd (vanligtvis en makro‑platshållare) om du inte fäster anpassad händelsekod.

## Vanliga fallgropar och hur man undviker dem

| Symptom                              | Orsak                              | Lösning |
|--------------------------------------|------------------------------------|---------|
| Knappen visas som en tom ruta       | Värdapplikationen blockerar ActiveX   | Justera säkerhetsinställningarna eller signera kontrollen. |
| Rubriken visas inte                | Fel egenskap (`Text` vs `Caption`) | Använd `Caption` för CommandButton‑kontroller. |
| Knappen är feljusterad                  | Blandning av pixel‑ och punkt‑enheter       | Håll dig till punkter; byggaren förväntar sig punkter. |

## Nästa steg

* **Lägg till interaktiva knapp**‑åtgärder genom att länka kontrollen till ett VBA‑makro eller en .NET‑händelsehanterare.  
* Utforska andra ActiveX‑kontroller (t.ex. `CheckBox`, `ComboBox`) med samma `InsertForms2OleControl`‑mönster.  
* Om du behöver **lägga till interaktiva knappar** på flera sidor, kapsla in insättningslogiken i en verktygsklass som visas ovan.

---

### Slutsats

Du vet nu hur du **infogar kommandoknapp** i ett dokument, **lägger till interaktiva knapp**‑funktioner, **ställer in knapptext**, och korrekt **lägger till activex‑kontroll** med ett enkelt C#‑kodstycke. Experimentera med olika storlekar, rubriker och händelsebindningar för att anpassa knappen till ditt programs arbetsflöde.

Lycka till med kodandet, och dela gärna dina varianter i kommentarerna!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man infogar ActiveX‑knapp i Word – Ställ in knappens rubrik](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Hur man sätter knappens position i ett Word‑dokument med Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Skapa ett tomt Word‑dokument och lägg till en ActiveX‑knapp (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}