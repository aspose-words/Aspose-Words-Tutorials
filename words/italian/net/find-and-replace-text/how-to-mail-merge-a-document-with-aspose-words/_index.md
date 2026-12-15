---
category: general
date: 2026-11-28
description: Come eseguire il mail merge di un documento con Aspose.Words, creare
  rapidamente i file dei documenti uniti, sostituire i segnaposto e suddividere le
  sezioni del file docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: it
lastmod: 2026-11-28
og_description: Come eseguire il mail merge di un documento con Aspose.Words, creare
  il documento unito, sostituire i segnaposto e dividere i file docx in modo efficiente.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Come eseguire il mail merge di un documento con Aspose.Words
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
title: Come eseguire il mail merge di un documento con Aspose.Words
url: /it/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come eseguire il mail merge di un documento con Aspose.Words

Se hai bisogno di **eseguire il mail merge** dei dati in un modello Word, questa guida ti mostra una soluzione completa end‑to‑end. Imparerai a creare file di documenti uniti, a sostituire placeholder in blocco e a dividere un grande DOCX per intestazione, tutto con l'API LowCode di Aspose.Words.

Il tutorial copre tre compiti reali:

1. Eseguire il mail merge di un semplice array di oggetti in un modello.  
2. Eseguire la sostituzione di placeholder in blocco sul file unito.  
3. Dividere un grande DOCX in file separati in base ai livelli di intestazione.  

Non è necessario alcuno strumento esterno; l'unico prerequisito è un ambiente di sviluppo .NET (Visual Studio 2022 o successivo) e una licenza Aspose.Words per .NET.

![Flusso di lavoro di mail merge di Aspose.Words in Visual Studio](image.png)

---

## Come eseguire il mail merge di un documento con Aspose.Words

Il mail merge inserisce righe di dati nei campi di merge predefiniti all'interno di un modello Word. La classe LowCode `MailMerger` astrae la gestione low‑level di OpenXML, così puoi concentrarti sui dati.

### Passo 1 – Preparare la fonte dati

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Perché è importante:** I nomi delle proprietà (`Name`, `Age`) corrispondono direttamente ai campi di merge come `{{Name}}` e `{{Age}}` in `Template.docx`. Se un campo è mancante, Aspose.Words lascia il placeholder invariato, il che ti aiuta a individuare le discrepanze in anticipo.

### Passo 2 – Eseguire il mail merge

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

> **Risultato:** `Result.docx` ora contiene una pagina separata per ogni persona, con i campi di merge sostituiti dai valori corrispondenti.

#### Consiglio professionale
Se il tuo modello contiene sezioni ripetitive (ad esempio, una riga di tabella), posiziona i campi di merge all'interno di un **controllo di contenuto ripetibile**. Aspose.Words espande automaticamente il controllo per ogni riga di dati.

---

## Come creare un documento unito con sostituzione di placeholder in blocco

Dopo il mail merge potresti dover inserire valori aziendali (URL del logo, nome dell'azienda, ecc.) che non fanno parte della fonte dati. La classe `Replacer` gestisce efficientemente la sostituzione di placeholder in blocco.

### Passo 3 – Definire le mappature dei placeholder

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Perché usare un dizionario:** Fornisce un tempo di ricerca O(1) per ogni placeholder, rendendo il passaggio di sostituzione lineare rispetto alle dimensioni del documento.

### Passo 4 – Eseguire il replacer

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Risultato:** `Replaced.docx` contiene il nome dell'azienda e l'URL del logo in ogni occorrenza di `{{Company}}` e `{{LogoUrl}}`.

#### Problema comune
I placeholder devono essere **esattamente** come appaiono nel documento, includendo le parentesi graffe e la sensibilità al maiuscolo/minuscolo. Una chiave non corrispondente lascia silenziosamente il placeholder invariato.

---

## Come dividere file docx per intestazione usando Aspose.Words

Grandi contratti o report sono spesso organizzati con stili di intestazione (Heading 1, Heading 2, …). Dividere un documento del genere in sezioni individuali semplifica l'elaborazione a valle.

### Passo 5 – Chiamare lo splitter

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Cosa succede:** L'API analizza il file di origine alla ricerca di paragrafi di intestazione. Per ogni intestazione, crea un nuovo DOCX che inizia con quella intestazione e include tutto il contenuto successivo fino alla successiva intestazione dello stesso livello.

#### Gestione dei casi limite
* **Intestazioni nidificate:** Se hai Heading 2 sotto un Heading 1, lo splitter crea file separati per ogni Heading 2 mantenendo la gerarchia all'interno di ciascun file.  
* **Sezioni vuote:** Lo splitter salta le intestazioni che non hanno contenuto dopo di esse, evitando file di zero byte.

---

## Come utilizzare l'API LowCode di Aspose.Words in un progetto reale

Di seguito è riportata un'applicazione console minima, **eseguibile**, che collega i tre passaggi. Copia il codice in un nuovo progetto console .NET 6, sostituisci `YOUR_DIRECTORY` con un percorso assoluto o relativo, e avvia.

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

**Output previsto**

```
All operations completed successfully.
```

La console conferma che le tre operazioni sono terminate senza eccezioni. Apri la cartella `Docs` per verificare:

* `Result.docx` – dati uniti solo.  
* `Replaced.docx` – dati uniti + placeholder aziendali.  
* `SplitOutput\*.docx` – un file per ogni intestazione da `LargeDocument.docx`.

---

## Conclusione

Ora sai **come eseguire il mail merge** dei dati con Aspose.Words, **creare file di documenti uniti**, sostituire placeholder in blocco e **come dividere file docx** per intestazione. L'API LowCode elimina il boilerplate di OpenXML mantenendo il codice leggibile e manutenibile.

**Passi successivi**

* Esplora **come usare aspose** per funzionalità avanzate come campi condizionali, inserimento di immagini o conversione PDF.  
* Combina lo splitter con un servizio in background per elaborare automaticamente i contratti in arrivo.  
* Sperimenta con fonti dati personalizzate (ad esempio `DataTable` o JSON) per ampliare gli scenari di **creazione di documenti uniti**.

Sentiti libero di adattare l'esempio ai tuoi modelli, ai tuoi modelli di dati e alle strutture di cartelle. Buona automazione!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to replace placeholders in docx files with Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [How to Merge Multiple DOCX Files Using Aspose.Words for Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}