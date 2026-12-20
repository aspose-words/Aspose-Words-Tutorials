---
category: general
date: 2026-12-20
description: Voer mailmerge uit in C# snel – leer een Word‑sjabloon te laden, het
  met gegevens te vullen en de samenvoeging in enkele minuten te automatiseren.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: nl
lastmod: 2026-12-20
og_description: Voer mail merge uit in C# om een Word‑sjabloon te laden, het met gegevens
  te vullen en de samenvoeging te automatiseren. Volg de stapsgewijze handleiding
  voor een volledige, uitvoerbare oplossing.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mail merge in C# – load, fill, and automate a Word template
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: How to execute mail merge in C# using a Word template
url: /nl/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe mail merge uit te voeren in C# met een Word‑sjabloon

Als je **mail merge wilt uitvoeren** in een .NET‑applicatie, laat deze gids je zien hoe je een **Word‑sjabloon laadt**, het vult met een `DataTable`, en **word‑merge automatiseert** met slechts een paar regels code. Of je nu gepersonaliseerde brieven, facturen of certificaten genereert, het hier getoonde patroon werkt voor elk **mail merge Word‑document**.

Je rondt de tutorial af met een compleet, kant‑klaar programma dat een samengevoegd `.docx`‑bestand maakt vanuit een sjabloon. De enige vereisten zijn een recente .NET‑SDK en de Aspose.Words for .NET‑bibliotheek.

## Wat je zult leren

* Hoe **Word‑sjabloonbestanden** veilig te **laden**.  
* Hoe **Word‑sjabloon**‑velden te **vullen** met een `DataTable`.  
* Hoe **mail merge uit te voeren** met de ingebouwde `Document.MailMerge`‑API.  
* Hoe **word‑merge te automatiseren** voor batchverwerking of geplande taken.  
* Tips voor het omgaan met randgevallen zoals ontbrekende velden of grote datasets.

### Vereisten

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 of later | Biedt moderne taalfeatures en langdurige ondersteuning. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Levert de `Document`‑klasse en mail‑merge functionaliteit. |
| Een Word‑sjabloon (`template.docx`) met merge‑velden zoals `«FirstName»` en `«LastName»` | De bron van het **mail merge Word‑document**. |
| Basis C#‑kennis | Nodig om de code‑stroom te begrijpen. |

> **Pro tip:** Bewaar je sjabloon in een map die deel uitmaakt van het project en stel de eigenschap *Copy to Output Directory* in op *Copy always*; dit garandeert dat het pad zowel in Visual Studio als na publicatie werkt.

## Mail merge uitvoeren met Aspose.Words

De kern van de oplossing is een vijf‑stappen‑stroom die overeenkomt met de code‑fragment hieronder. Elke stap wordt uitgelegd, gevolgd door een compleet, uitvoerbaar programma.

### Stap 1 – Laad het Word‑sjabloon

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Waarom dit belangrijk is*: Het laden van het sjabloon creëert een in‑memory `Document`‑object dat het **mail merge Word‑document** vertegenwoordigt. Als het bestand niet gevonden kan worden, gooit Aspose.Words een `FileNotFoundException`, dus het gebruik van `Path.Combine` met `AppContext.BaseDirectory` zorgt voor een betrouwbaar pad.

### Stap 2 – Maak en vul een `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Waarom dit belangrijk is*: De `DataTable` fungeert als gegevensbron voor de **fill word template**‑operatie. Kolomnamen moeten exact overeenkomen met de merge‑veldnamen in het sjabloon; anders blijft het veld ongewijzigd in de output.

### Stap 3 – Voer de mail‑merge uit

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Wanneer je **mail merge uitvoert**, doorloopt Aspose.Words elke `DataRow`, vervangt de overeenkomstige merge‑velden, en schrijft het resultaat terug naar `doc`. De methode gooit een `ArgumentException` als een kolomnaam niet bestaat in het sjabloon, waardoor je mismatches vroegtijdig kunt opvangen.

### Stap 4 – Sla het samengevoegde resultaat op

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Het opslaan van het document schrijft de **automate word merge**‑output naar schijf. Het resulterende bestand bevat één doorlopend document met alle rijen opeenvolgend samengevoegd. Als je afzonderlijke bestanden per rij nodig hebt, kun je over de rijen itereren en het sjabloon voor elke iteratie klonen (zie de sectie “Geavanceerd scenario” hieronder).

### Stap 5 – Verifieer de operatie

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Het console‑bericht bevestigt dat de merge geslaagd is en vertelt je waar het bestand zich bevindt.

## Word‑sjabloon laden – best practices

* **Absolute vs. relative paths** – Gebruik `Path.Combine(AppContext.BaseDirectory, "template.docx")` voor betrouwbare deployment.  
* **Encoding** – Het sjabloon moet een geldig Open XML `.docx`‑bestand zijn. Binaire `.doc`‑bestanden worden ook ondersteund maar kunnen conversie vereisen.  
* **Read‑only protection** – Als het sjabloon alleen‑lezen is, laadt Aspose.Words het nog steeds, maar zorg ervoor dat het uitvoerpad naar een schrijfbare locatie wijst.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Vul het Word‑sjabloon met dynamische data

Naast een eenvoudige `DataTable` kun je een collectie van gewone CLR‑objecten leveren. Aspose.Words mappt eigenschapsnamen automatisch naar merge‑velden.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Deze aanpak voelt natuurlijker aan wanneer je data afkomstig is van een ORM zoals Entity Framework.

## Automatiseer word‑merge voor batch‑taken

Wanneer je ’s nachts duizenden gepersonaliseerde brieven moet genereren, wikkel je de merge‑logica in een achtergrondservice of een geplande Azure‑Function. Belangrijke punten:

* **Reuse the template** – Laad het één keer, en kloon het vervolgens voor elke iteratie om herhaald I/O te vermijden.  
* **Stream the output** – Gebruik `MemoryStream` om schijf‑I/O te vermijden wanneer het resultaat direct naar e‑mail of cloud‑opslag wordt gestuurd.  
* **Handle missing fields** – Stel `doc.MailMerge.UseNonMergeFields = true` in om onbekende velden onaangeroerd te laten, of log ze voor latere correctie.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Volledig uitvoerbaar voorbeeld

Kopieer de onderstaande code in een nieuw `.NET 6` console‑project, voeg het `Aspose.Words` NuGet‑pakket toe, en plaats een `template.docx`‑bestand in de project‑root.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Verwachte output**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Open `merged.docx` – je ziet twee brieven, één voor **John Doe** en een andere voor **Jane Smith**, elk met de merge‑velden dienovereenkomstig vervangen.

## Veelgestelde vragen en afhandeling van randgevallen

| Question | Answer |
|----------|--------|
| *Wat als een merge‑veld ontbreekt in het sjabloon?* | `doc.MailMerge.Execute` gooit een `ArgumentException`. Valideer eerst kolomnamen, of stel `doc.MailMerge.UseNonMergeFields = true` in om ontbrekende velden te negeren. |
| *Kan ik afbeeldingen of rijke inhoud samenvoegen?* | Ja. Implementeer `doc.MailMerge.FieldMergingCallback` en roep `DocumentBuilder.InsertImage` aan binnen de callback. |
| *Hoe genereer ik afzonderlijke bestanden per rij?* | Itereer over `DataTable.Rows`, kloon het originele `Document` voor elke rij, voer de merge uit voor die enkele rij, en roep `Save` aan met een unieke bestandsnaam. |
| *Is de merge thread‑safe?* | De `Document`‑klasse is **niet** thread‑safe. Maak een aparte `Document`‑instantie per thread of bescherm de merge met een lock. |

## Conclusie

Je weet nu hoe je **mail merge kunt uitvoeren** in C# door een Word‑sjabloon te laden, het te vullen met data, en **word‑merge te automatiseren** voor zowel enkel‑document‑ als batch‑scenario’s. Vanaf hier kun je experimenteren met aangepaste callbacks voor afbeeldingen, de output streamen naar clouddiensten, of de logica integreren in achtergrondworkers voor grootschalige documentgeneratie. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden gedemonstreerd. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Move To Merge Field In Word Document](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Insert Document At Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}