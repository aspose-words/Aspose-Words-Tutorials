---
category: general
date: 2026-11-28
description: Maak snel een Word‑document met een platte‑tekstbesturingselement. Leer
  stap‑voor‑stap hoe je een platte‑tekst‑SDT in een Word‑bestand invoegt met Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: nl
lastmod: 2026-11-28
og_description: Maak een Word‑document met een platte‑tekstbesturingselement in C#.
  Volg deze volledige gids om gestructureerde documenttags toe te voegen met Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Maak een Word-document met een platte‑tekstbesturing – C#‑gids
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
title: Maak een Word-document met een platte‑tekstbesturingselement in C# met Aspose.Words
url: /nl/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak een Word‑document met een platte‑tekst‑besturingselement in C# met Aspose.Words

Als je een **Word‑document maken** moet dat interactieve velden bevat, laat deze gids je zien hoe je een **platte‑tekst‑besturingselement invoegen** (een Structured Document Tag, of SDT) kunt doen met behulp van de Aspose.Words‑bibliotheek. Aan het einde van de tutorial heb je een volledig functioneel `.docx`‑bestand met een getitelde platte‑tekst‑content‑control klaar voor invoer door de gebruiker.

Het maken van een Word‑document met een besturingselement is een veelvoorkomende eis voor contracten, formulieren en gegevens‑verzamelingssjablonen. De onderstaande stappen behandelen projectconfiguratie, code‑uitleg en optionele variaties zodat je de oplossing kunt aanpassen aan je eigen scenario's.

---

## Wat je nodig hebt

- .NET 6.0 SDK of later (de code werkt ook met .NET Framework 4.7+)
- Visual Studio 2022 (of een andere C#‑IDE)
- Aspose.Words for .NET 23.11 of nieuwer – je kunt een gratis proefversie of een gelicentieerde kopie verkrijgen via de [Aspose‑website](https://products.aspose.com/words/net/).
- Basiskennis van C# en het concept van Structured Document Tags (SDTs).

---

## Stap 1: Een nieuw console‑project opzetten

Begin met het aanmaken van een nieuw console‑programma. Dit houdt het voorbeeld geïsoleerd en maakt het eenvoudig om uit te voeren.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

Het `dotnet add package`‑commando haalt het nieuwste Aspose.Words‑NuGet‑pakket op, zodat je de API’s hebt die nodig zijn om **Word‑documenten maken**.

---

## Stap 2: Schrijf het volledige C#‑programma

Maak een bestand genaamd `Program.cs` (of vervang het automatisch aangemaakte bestand) met de volgende inhoud. De code is zelfstandig, dus je kunt hem direct kopiëren‑plakken in je project en meteen uitvoeren.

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

### Waarom elk onderdeel belangrijk is

| Regel | Reden |
|------|--------|
| `new Document()` | Start met een schoon canvas voor het **Word‑document maken**. |
| `new DocumentBuilder(doc)` | Biedt een vloeiende API voor het invoegen van knooppunten zonder handmatig de DOM te beheren. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Dit is de kernoperatie die een **platte‑tekst‑besturingselement invoegen** in het bestand. |
| `sdt.Title = "CustomerName"` | Titels worden door Word gebruikt om het besturingselement programmatisch en voor toegankelijkheid te identificeren. |
| `builder.InsertNode(sdt)` | Plaatst het besturingselement op de gewenste locatie in de documentstroom. |
| `builder.Writeln("Enter name here")` | Levert een handige tijdelijke aanduiding; je kunt dit vervangen door elke standaardwaarde. |
| `doc.Save(outputPath)` | Slaat de **Word‑document maken**‑operatie op in een `.docx`‑bestand dat geopend kan worden in Microsoft Word of een compatibele viewer. |

---

## Stap 3: Het programma uitvoeren en het resultaat verifiëren

Voer de applicatie uit:

```bash
dotnet run
```

Je zou de volgende console‑output moeten zien:

```
Word document saved to: SDT.docx
```

Open `SDT.docx` in Microsoft Word. Je ziet een platte‑tekst‑content‑control met de titel **CustomerName** die de tekst **Enter name here** bevat. Het besturingselement gedraagt zich als een normaal tekstvak, maar wordt door Word herkend als een Structured Document Tag, waardoor verdere automatisering mogelijk is (bijv. databinding of formulierverzending).

---

## Stap 4: Optionele aanpassingen

### 4.1 Het type besturingselement wijzigen

Als je een rijkere invoer nodig hebt (rich text, dropdown, checkbox), vervang dan `SdtType.PlainText` door een andere enum‑waarde:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Een standaardwaarde instellen in plaats van tijdelijke aanduiding

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Opslaan in andere formaten

Aspose.Words kan exporteren naar PDF, HTML en meer:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Het besturingselement toevoegen aan een bestaand document

Als je al een sjabloon hebt (`Template.docx`), laad dat dan in plaats van een nieuw `Document` te maken:

```csharp
Document doc = new Document("Template.docx");
```

Alle volgende stappen blijven identiek, waardoor je een **platte‑tekst‑besturingselement invoegen** kunt in elk reeds bestaand Word‑bestand.

---

## Veelvoorkomende valkuilen en pro‑tips

- **Licensing** – Aspose.Words werkt in proefmodus met een watermerk. Pas een geldige licentie toe voordat je productiecode levert om het watermerk te vermijden en de volledige prestaties te ontgrendelen.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Versie‑compatibiliteit** – De getoonde API werkt met Aspose.Words 23.11+. Oudere versies kunnen andere constructors gebruiken; raadpleeg de release‑notes bij compileerfouten.  
- **Thread‑veiligheid** – `Document`‑objecten zijn niet thread‑safe. Maak per thread een aparte instantie aan bij het parallel genereren van veel documenten.  
- **Naamgevingsconventies** – Gebruik betekenisvolle `Title`‑waarden voor SDTs; het content‑control‑paneel van Word toont deze titels, waardoor downstream verwerking (bijv. mail‑merge) eenvoudiger wordt.

---

## Verwachte output

| Bestand | Beschrijving |
|------|-------------|
| `SDT.docx` | Een Word‑bestand met één platte‑tekst‑content‑control met de titel **CustomerName** en de tijdelijke aanduiding **Enter name here**. |
| Console | Drukt het opslagpad af, waarmee wordt bevestigd dat de **Word‑document maken**‑operatie geslaagd is. |

Hieronder staat een screenshot van het resulterende document (de afbeelding is ter illustratie; het daadwerkelijke besturingselement is interactief).

![Create word document with a plain‑text control](/images/sdt-screenshot.png "A Word document showing a plain‑text content control titled CustomerName")

*Afbeeldings‑alt‑tekst: “Word‑document met een platte‑tekst‑besturingselement weergegeven in Microsoft Word”.*

---

## Conclusie

Je weet nu hoe je een **Word‑document maken** programmatically kunt en een **platte‑tekst‑besturingselement invoegen** met Aspose.Words voor .NET. Het volledige voorbeeld toont projectconfiguratie, de essentiële API‑aanroepen en verschillende aanpassingsopties die je kunt uitbreiden voor real‑world formulier‑automatisering.

---

## Volgende stappen

- Verken andere SDT‑typen zoals `DropdownList` of `DatePicker` om rijkere formulieren te bouwen.  
- Combineer deze aanpak met Aspose.Pdf om multi‑format rapporten te genereren die hetzelfde datamodel delen.  
- Onderzoek de XML‑structuur van Word (`doc.MainDocumentPart`) als je besturingselementen wilt manipuleren buiten de high‑level API.

Voel je vrij om met de code te experimenteren, de titels aan te passen en de oplossing te integreren in grotere document‑generatie‑pijplijnen. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Maak een leeg Word‑document en voeg een platte‑tekst‑content‑control toe met Aspose.Words voor .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Hoe een platte‑tekst‑content‑control in een Word‑document in te voegen met de Aspose.Words API voor .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Hoe Content Control toevoegen en Word‑document maken met Aspose – Compleet](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}