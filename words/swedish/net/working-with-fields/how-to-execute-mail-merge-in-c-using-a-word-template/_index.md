---
category: general
date: 2026-12-20
description: Utför kopplad utskrift i C# snabbt – lär dig att ladda en Word‑mall,
  fylla den med data och automatisera sammanslagningen på några minuter.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: sv
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Utför kopplad utskrift i C# – ladda, fyll i och automatisera en Word-mall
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
title: Hur man utför kopplad utskrift i C# med en Word‑mall
url: /sv/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man utför mail merge i C# med en Word‑mall

Om du behöver **utföra mail merge** i en .NET‑applikation visar den här guiden hur du **laddar en Word‑mall**, fyller den med en `DataTable` och **automatiserar word merge** med bara några rader kod. Oavsett om du genererar personliga brev, fakturor eller certifikat fungerar mönstret som demonstreras här för alla **mail merge word‑dokument**.

Du avslutar tutorialen med ett komplett, körklart program som skapar en sammanslagen `.docx`‑fil från en mall. De enda förutsättningarna är ett aktuellt .NET‑SDK och Aspose.Words for .NET‑biblioteket.

## Vad du kommer att lära dig

* Hur du **laddar word‑mall**‑filer på ett säkert sätt.  
* Hur du **fyller word‑mall**‑fält med en `DataTable`.  
* Hur du **utför mail merge** med det inbyggda `Document.MailMerge`‑API‑et.  
* Hur du **automatiserar word merge** för batch‑bearbetning eller schemalagda jobb.  
* Tips för att hantera kantfall som saknade fält eller stora datamängder.

### Förutsättningar

| Krav | Orsak |
|-------------|--------|
| .NET 6.0 eller senare | Ger moderna språkfunktioner och långsiktigt stöd. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Tillhandahåller `Document`‑klassen och mail‑merge‑funktionaliteten. |
| En Word‑mall (`template.docx`) som innehåller sammanslagningsfält som `«FirstName»` och `«LastName»` | Källan till **mail merge word‑dokumentet**. |
| Grundläggande C#‑kunskaper | Krävs för att förstå kodflödet. |

> **Pro tip:** Placera din mall i en mapp som är en del av projektet och sätt dess *Copy to Output Directory*-egenskap till *Copy always*; detta garanterar att sökvägen fungerar både i Visual Studio och efter publicering.

## Utför mail merge med Aspose.Words

Kärnan i lösningen är ett femsteg‑flöde som speglar kodsnutten nedan. Varje steg förklaras, följt av ett komplett, körbart program.

### Steg 1 – Ladda Word‑mallen

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Varför detta är viktigt*: Att ladda mallen skapar ett `Document`‑objekt i minnet som representerar **mail merge word‑dokumentet**. Om filen inte kan hittas kastar Aspose.Words ett `FileNotFoundException`, så att använda `Path.Combine` med `AppContext.BaseDirectory` säkerställer en pålitlig sökväg.

### Steg 2 – Skapa och fyll en `DataTable`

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

*Varför detta är viktigt*: `DataTable` fungerar som datakälla för **fill word template**‑operationen. Kolumnnamnen måste exakt matcha sammanslagningsfältnamnen i mallen; annars förblir fältet oförändrat i resultatet.

### Steg 3 – Utför mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

När du **utför mail merge** itererar Aspose.Words över varje `DataRow`, ersätter motsvarande sammanslagningsfält och skriver tillbaka resultatet till `doc`. Metoden kastar ett `ArgumentException` om något kolumnnamn saknas i mallen, vilket hjälper dig att fånga missmatchningar tidigt.

### Steg 4 – Spara det sammanslagna resultatet

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Att spara dokumentet skriver **automate word merge**‑utdata till disk. Den resulterande filen innehåller ett kontinuerligt dokument med alla rader sammanslagna i sekvens. Om du behöver separata filer per rad kan du loopa över raderna och klona mallen för varje iteration (se avsnittet “Avancerat scenario” nedan).

### Steg 5 – Verifiera operationen

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Konsolmeddelandet bekräftar att sammanslagningen lyckades och talar om var filen finns.

## Ladda en Word‑mall – bästa praxis

* **Absoluta vs. relativa sökvägar** – Använd `Path.Combine(AppContext.BaseDirectory, "template.docx")` för pålitlig distribution.  
* **Kodning** – Mallen måste vara ett giltigt Open XML `.docx`. Binära `.doc`‑filer stöds också men kan kräva konvertering.  
* **Skrivskydd** – Om mallen är skrivskyddad kan Aspose.Words ändå läsa den, men se till att utskrifts‑sökvägen pekar på en skrivbar plats.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Fyll Word‑mallen med dynamisk data

Utöver en enkel `DataTable` kan du leverera en samling av vanliga CLR‑objekt. Aspose.Words mappar egenskapsnamn till sammanslagningsfält automatiskt.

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

Detta känns mer naturligt när dina data kommer från ett ORM som Entity Framework.

## Automatisera word merge för batch‑jobb

När du behöver generera tusentals personliga brev varje natt, paketera sammanslagningslogiken i en bakgrundstjänst eller en schemalagd Azure Function. Viktiga punkter:

* **Återanvänd mallen** – Ladda den en gång och klona den för varje iteration för att undvika upprepad I/O.  
* **Strömma utdata** – Använd `MemoryStream` för att undvika disk‑I/O när resultatet skickas direkt till e‑post eller molnlagring.  
* **Hantera saknade fält** – Sätt `doc.MailMerge.UseNonMergeFields = true` för att låta okända fält förbli orörda, eller logga dem för senare korrigering.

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

## Komplett körbart exempel

Kopiera koden nedan till ett nytt `.NET 6`‑konsolprojekt, lägg till `Aspose.Words`‑NuGet‑paketet och placera en `template.docx`‑fil i projektets rot.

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

**Förväntad utdata**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Öppna `merged.docx` – du kommer att se två brev, ett för **John Doe** och ett för **Jane Smith**, där sammanslagningsfälten har ersatts på motsvarande sätt.

## Vanliga frågor och hantering av kantfall

| Fråga | Svar |
|----------|--------|
| *Vad händer om ett sammanslagningsfält saknas i mallen?* | `doc.MailMerge.Execute` kastar ett `ArgumentException`. Validera kolumnnamnen först, eller sätt `doc.MailMerge.UseNonMergeFields = true` för att ignorera saknade fält. |
| *Kan jag sammanslå bilder eller rik innehåll?* | Ja. Implementera `doc.MailMerge.FieldMergingCallback` och anropa `DocumentBuilder.InsertImage` i callback‑metoden. |
| *Hur genererar jag separata filer per rad?* | Loopa genom `DataTable.Rows`, klona det ursprungliga `Document` för varje rad, utför merge för den enskilda raden och anropa `Save` med ett unikt filnamn. |
| *Är merge trådsäker?* | `Document`‑klassen är **inte** trådsäker. Skapa en separat `Document`‑instans per tråd eller skydda sammanslagningen med en låsning. |

## Slutsats

Du vet nu hur du **utför mail merge** i C# genom att ladda en Word‑mall, fylla den med data och **automatisera word merge** för både enskilda dokument och batch‑scenarier. Därefter kan du experimentera med egna callbacks för bilder, strömma utdata till molntjänster eller integrera logiken i bakgrundsprocesser för storskalig dokumentgenerering. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande tutorials täcker närliggande ämnen som bygger vidare på teknikerna i den här guiden. Varje resurs innehåller kompletta kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationssätt i dina egna projekt.

- [Hur man gör mail merge och konverterar DOCX till PDF i C# – Komplett Aspose‑guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Flytta till sammanslagningsfält i Word‑dokument](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Infoga dokument vid mail merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}