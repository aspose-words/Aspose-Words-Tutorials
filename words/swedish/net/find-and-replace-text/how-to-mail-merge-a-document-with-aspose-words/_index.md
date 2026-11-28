---
category: general
date: 2026-11-28
description: Hur man utför en kopplad utskick av ett dokument med Aspose.Words och
  snabbt skapar sammanslagna dokumentfiler, ersätter platshållare och delar docx‑sektioner.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: sv
lastmod: 2026-11-28
og_description: Hur du gör en postförening av ett dokument med Aspose.Words, skapar
  ett sammanslaget dokument, ersätter platshållare och delar docx-filer effektivt.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Hur man gör en mail merge av ett dokument med Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Hur man utför en kopplad utskick av ett dokument med Aspose.Words
url: /sv/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man utför en mail merge av ett dokument med Aspose.Words

Om du behöver **mail merge** data till en Word‑mall, visar den här guiden en komplett end‑to‑end‑lösning. Du kommer att lära dig hur du skapar sammanslagna dokumentfiler, ersätter massiva platshållare och delar upp en stor DOCX efter rubrik – allt med Aspose.Words LowCode‑API.

Handledningen täcker tre verkliga uppgifter:

1. Maila ihop en enkel array av objekt i en mall.  
2. Utför massiva platshållar‑ersättningar i den sammanslagna filen.  
3. Dela en stor DOCX i separata filer baserat på rubriknivåer.  

Ingen extern verktyg behövs; det enda förutsättningen är en .NET‑utvecklingsmiljö (Visual Studio 2022 eller senare) och en Aspose.Words för .NET‑licens.

![Aspose.Words mail merge‑arbetsflöde i Visual Studio](image.png)

---

## Så utför du en mail merge av ett dokument med Aspose.Words

Mail merging infogar rader med data i fördefinierade sammanslagningsfält i en Word‑mall. LowCode‑klassen `MailMerger` abstraherar den lågnivå‑OpenXML‑hanteringen, så att du kan fokusera på datan.

### Steg 1 – Förbered datakällan

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Varför detta är viktigt:** Egennamnen (`Name`, `Age`) mappar direkt till sammanslagningsfält som `{{Name}}` och `{{Age}}` i `Template.docx`. Om ett fält saknas lämnar Aspose.Words platshållaren orörd, vilket hjälper dig att upptäcka mismatch tidigt.

### Steg 2 – Utför mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Resultat:** `Result.docx` innehåller nu en separat sida för varje person, med sammanslagningsfälten ersatta av motsvarande värden.

#### Pro tip
Om din mall innehåller upprepande sektioner (t.ex. en tabellrad), placera sammanslagningsfälten i en **repeatable content control**. Aspose.Words expanderar automatiskt kontrollen för varje datarad.

---

## Så skapar du ett sammanslaget dokument med massiv platshållar‑ersättning

Efter mail merge kan du behöva injicera företagsomfattande värden (logotyp‑URL, företagsnamn osv.) som inte ingår i datakällan. Klassen `Replacer` hanterar massiva platshållar‑ersättningar effektivt.

### Steg 3 – Definiera platshållarmappningar

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Varför använda en dictionary:** Den ger O(1) uppslagstid för varje platshållare, vilket gör ersättningspasset linjärt i dokumentets storlek.

### Steg 4 – Kör ersättaren

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Resultat:** `Replaced.docx` innehåller företagsnamnet och logotyp‑URL:n i varje förekomst av `{{Company}}` och `{{LogoUrl}}`.

#### Vanligt fallgropp
Platshållare måste vara **exakt** som de visas i dokumentet, inklusive klammerparenteser och skiftlägeskänslighet. En felaktig nyckel lämnar tyst platshållaren oförändrad.

---

## Så delar du docx‑filer efter rubrik med Aspose.Words

Stora kontrakt eller rapporter är ofta organiserade med rubrikstilar (Heading 1, Heading 2, …). Att dela ett sådant dokument i enskilda sektioner förenklar efterföljande bearbetning.

### Steg 5 – Anropa splittern

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Vad som händer:** API‑et skannar källfilen efter rubrikparagrafer. För varje rubrik skapas en ny DOCX som börjar med den rubriken och inkluderar allt efterföljande innehåll fram till nästa rubrik på samma nivå.

#### Edge case handling
* **Inbäddade rubriker:** Om du har Heading 2 under en Heading 1, skapar splittern separata filer för varje Heading 2 samtidigt som hierarkin bevaras i varje fil.  
* **Tomma sektioner:** Splittern hoppar över rubriker som saknar innehåll efter sig, vilket förhindrar noll‑byte‑filer.

---

## Så använder du Aspose.Words LowCode‑API i ett riktigt projekt

Nedan är ett minimalt, **körbart** konsolprogram som knyter ihop de tre stegen. Kopiera koden till ett nytt .NET 6‑konsolprojekt, ersätt `YOUR_DIRECTORY` med en absolut eller relativ sökväg, och kör.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Förväntat resultat**

```
All operations completed successfully.
```

Konsolen bekräftar att de tre operationerna avslutades utan undantag. Öppna mappen `Docs` för att verifiera:

* `Result.docx` – endast sammanslagen data.  
* `Replaced.docx` – sammanslagen data + företags‑platshållare.  
* `SplitOutput\*.docx` – en fil per rubrik från `LargeDocument.docx`.

---

## Slutsats

Du vet nu **hur man mail merge** data med Aspose.Words, **skapar sammanslagna dokument**‑filer, ersätter massiva platshållare och **hur man delar docx**‑filer efter rubrik. LowCode‑API:t tar bort boilerplate‑koden för OpenXML samtidigt som koden förblir läsbar och underhållbar.

**Nästa steg**

* Utforska **hur man använder aspose** för avancerade funktioner som villkorsfält, bildinfogning eller PDF‑konvertering.  
* Kombinera splittern med en bakgrundstjänst för att automatiskt bearbeta inkommande kontrakt.  
* Experimentera med anpassade datakällor (t.ex. `DataTable` eller JSON) för att bredda **skapa sammanslagna dokument**‑scenarierna.

Känn dig fri att anpassa exemplet till dina egna mallar, datamodeller och mappstrukturer. Lycka till med automatiseringen!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementationsmetoder i dina egna projekt.

- [Hur man ersätter platshållare i docx‑filer med Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Hur man mail merge‑ar och konverterar DOCX till PDF i C# – Komplett Aspose‑guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Hur man slår ihop flera DOCX‑filer med Aspose.Words för Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}