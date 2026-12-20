---
category: general
date: 2026-12-20
description: Rychle proveďte hromadnou korespondenci v C# – naučte se načíst šablonu
  Wordu, naplnit ji daty a během několika minut automatizovat sloučení.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: cs
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Proveďte hromadnou korespondenci v C# – načtěte, vyplňte a automatizujte
  šablonu Word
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
title: Jak provést hromadnou korespondenci v C# pomocí šablony Word
url: /cs/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak provést hromadnou korespondenci v C# pomocí šablony Word

Pokud potřebujete **provést hromadnou korespondenci** v aplikaci .NET, tento průvodce vám ukáže, jak **načíst šablonu Word**, naplnit ji pomocí `DataTable` a **automatizovat sloučení Wordu** pomocí několika řádků kódu. Ať už generujete personalizované dopisy, faktury nebo certifikáty, vzor zde předvedený funguje pro jakýkoli **dokument Word pro hromadnou korespondenci**.

Na konci tutoriálu budete mít kompletní, připravený program, který vytvoří sloučený soubor `.docx` ze šablony. Jedinými předpoklady jsou aktuální .NET SDK a knihovna Aspose.Words pro .NET.

## Co se naučíte

* Jak **bezpečně načíst soubory šablony Word**.  
* Jak **vyplnit pole šablony Word** pomocí `DataTable`.  
* Jak **provést hromadnou korespondenci** pomocí vestavěného API `Document.MailMerge`.  
* Jak **automatizovat sloučení Wordu** pro dávkové zpracování nebo naplánované úlohy.  
* Tipy pro řešení okrajových případů, jako jsou chybějící pole nebo velké datové sady.

### Požadavky

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Poskytuje moderní jazykové funkce a dlouhodobou podporu. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Poskytuje třídu `Document` a funkci hromadné korespondence. |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | Zdroj **dokumentu Word pro hromadnou korespondenci**. |
| Basic C# knowledge | Potřebné pro pochopení toku kódu. |

> **Tip:** Uchovávejte svou šablonu ve složce, která je součástí projektu, a nastavte její vlastnost *Copy to Output Directory* na *Copy always*; to zaručuje, že cesta funguje jak ve Visual Studio, tak po nasazení.

## Provedení hromadné korespondence s Aspose.Words

Jádrem řešení je pětikrokový proces, který odráží ukázkový kód níže. Každý krok je vysvětlen a následován kompletním, spustitelným programem.

### Krok 1 – Načtení šablony Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Proč je to důležité*: Načtení šablony vytvoří v‑paměti objekt `Document`, který představuje **dokument Word pro hromadnou korespondenci**. Pokud soubor nelze najít, Aspose.Words vyhodí `FileNotFoundException`, takže použití `Path.Combine` s `AppContext.BaseDirectory` zajišťuje spolehlivou cestu.

### Krok 2 – Vytvoření a naplnění `DataTable`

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

*Proč je to důležité*: `DataTable` slouží jako zdroj dat pro operaci **vyplnění šablony Word**. Názvy sloupců musí přesně odpovídat názvům sloučených polí v šabloně; jinak pole zůstane ve výstupu nezměněno.

### Krok 3 – Provedení hromadné korespondence

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Když **provedete hromadnou korespondenci**, Aspose.Words prochází každý `DataRow`, nahrazuje odpovídající sloučená pole a zapíše výsledek zpět do `doc`. Metoda vyhodí `ArgumentException`, pokud nějaký název sloupce v šabloně neexistuje, což vám pomůže odhalit nesoulady brzy.

### Krok 4 – Uložení sloučeného výsledku

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Uložení dokumentu zapíše výstup **automatizace sloučení Wordu** na disk. Výsledný soubor obsahuje jeden souvislý dokument se všemi řádky sloučenými sekvenčně. Pokud potřebujete samostatné soubory pro každý řádek, můžete iterovat přes řádky a klonovat šablonu pro každou iteraci (viz sekce „Pokročilý scénář“ níže).

### Krok 5 – Ověření operace

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Zpráva v konzoli potvrzuje, že sloučení bylo úspěšné a uvádí, kde najdete soubor.

## Načtení šablony Word – osvědčené postupy

* **Absolutní vs. relativní cesty** – Použijte `Path.Combine(AppContext.BaseDirectory, "template.docx")` pro spolehlivé nasazení.  
* **Kódování** – Šablona musí být platný Open XML `.docx`. Binární soubory `.doc` jsou také podporovány, ale mohou vyžadovat konverzi.  
* **Ochrana proti zápisu** – Pokud je šablona jen pro čtení, Aspose.Words ji stále načte, ale ujistěte se, že výstupní cesta ukazuje na zapisovatelnou lokaci.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Vyplnění šablony Word dynamickými daty

Mimo jednoduchý `DataTable` můžete poskytnout kolekci obyčejných CLR objektů. Aspose.Words automaticky mapuje názvy vlastností na sloučená pole.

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

Tento přístup působí přirozeněji, když data pocházejí z ORM, jako je Entity Framework.

## Automatizace sloučení Wordu pro dávkové úlohy

Když potřebujete každou noc vygenerovat tisíce personalizovaných dopisů, zabalte logiku sloučení do background služby nebo naplánované Azure Function. Klíčové body:

* **Znovupoužití šablony** – Načtěte ji jednou a poté ji klonujte pro každou iteraci, aby se předešlo opakovanému I/O.  
* **Streamování výstupu** – Použijte `MemoryStream` k vyhnutí se diskovému I/O, když je výsledek odesílán přímo e-mailem nebo do cloudového úložiště.  
* **Zpracování chybějících polí** – Nastavte `doc.MailMerge.UseNonMergeFields = true`, aby neznámá pole zůstala nedotčena, nebo je zaznamenejte pro pozdější opravu.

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

## Kompletní spustitelný příklad

Zkopírujte níže uvedený kód do nového konzolového projektu `.NET 6`, přidejte NuGet balíček `Aspose.Words` a umístěte soubor `template.docx` do kořenového adresáře projektu.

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

**Očekávaný výstup**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Otevřete `merged.docx` – uvidíte dva dopisy, jeden pro **John Doe** a druhý pro **Jane Smith**, přičemž sloučená pole budou nahrazena odpovídajícím způsobem.

## Časté otázky a řešení okrajových případů

| Question | Answer |
|----------|--------|
| *Co když v šabloně chybí sloučené pole?* | `doc.MailMerge.Execute` vyhodí `ArgumentException`. Nejprve ověřte názvy sloupců, nebo nastavte `doc.MailMerge.UseNonMergeFields = true`, aby se chybějící pole ignorovala. |
| *Mohu sloučit obrázky nebo bohatý obsah?* | Ano. Implementujte `doc.MailMerge.FieldMergingCallback` a v rámci callbacku zavolejte `DocumentBuilder.InsertImage`. |
| *Jak vygenerovat samostatné soubory pro každý řádek?* | Iterujte přes `DataTable.Rows`, klonujte původní `Document` pro každý řádek, proveďte sloučení pro tento jediný řádek a zavolejte `Save` s unikátním názvem souboru. |
| *Je sloučení thread‑safe?* | Třída `Document` **není** thread‑safe. Vytvořte samostatnou instanci `Document` pro každý vlákno nebo chraňte sloučení pomocí zámku. |

## Závěr

Nyní víte, jak **provést hromadnou korespondenci** v C# načtením šablony Word, naplněním daty a **automatizací sloučení Wordu** pro scénáře jak s jedním dokumentem, tak pro dávkové zpracování. Odtud můžete experimentovat s vlastními callbacky pro obrázky, streamovat výstup do cloudových služeb nebo integrovat logiku do background workerů pro generování dokumentů ve velkém měřítku. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak provést hromadnou korespondenci a převést DOCX na PDF v C# – Kompletní průvodce Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Přesun na sloučené pole ve Word dokumentu](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Vložení dokumentu při hromadné korespondenci](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}