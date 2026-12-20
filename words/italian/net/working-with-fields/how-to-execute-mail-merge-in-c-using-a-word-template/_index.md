---
category: general
date: 2026-12-20
description: Esegui il mail merge in C# rapidamente – impara a caricare un modello
  Word, riempirlo con i dati e automatizzare l'unione in pochi minuti.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: it
lastmod: 2026-12-20
og_description: Esegui il mail merge in C# per caricare un modello Word, riempirlo
  con i dati e automatizzare l’unione. Segui la guida passo‑passo per una soluzione
  completa e funzionante.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Esegui la stampa unione in C# – carica, compila e automatizza un modello
  Word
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
url: /it/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come eseguire il mail merge in C# usando un modello Word

Se hai bisogno di **eseguire il mail merge** in un'applicazione .NET, questa guida ti mostra come **caricare un modello Word**, riempirlo con un `DataTable` e **automatizzare il word merge** con poche righe di codice. Che tu stia generando lettere personalizzate, fatture o certificati, il modello mostrato qui funziona per qualsiasi **documento Word di mail merge**.

Concluderai il tutorial con un programma completo, pronto‑all'uso, che crea un file `.docx` unito a partire da un modello. I soli prerequisiti sono un SDK .NET recente e la libreria Aspose.Words per .NET.

## Cosa imparerai

* Come **caricare in modo sicuro i file modello Word**.  
* Come **riempire i campi del modello Word** usando un `DataTable`.  
* Come **eseguire il mail merge** con l'API integrata `Document.MailMerge`.  
* Come **automatizzare il word merge** per l'elaborazione batch o i lavori programmati.  
* Suggerimenti per gestire casi limite come campi mancanti o grandi insiemi di dati.

### Prerequisiti

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 o successivo | Fornisce funzionalità linguistiche moderne e supporto a lungo termine. |
| Aspose.Words per .NET (NuGet `Aspose.Words`) | Fornisce la classe `Document` e la funzionalità di mail‑merge. |
| Un modello Word (`template.docx`) contenente campi di merge come `«FirstName»` e `«LastName»` | La sorgente del **documento Word di mail merge**. |
| Conoscenze di base di C# | Necessarie per comprendere il flusso del codice. |

> **Consiglio professionale:** Mantieni il tuo modello in una cartella che fa parte del progetto e imposta la proprietà *Copy to Output Directory* su *Copy always*; questo garantisce che il percorso funzioni sia in Visual Studio sia dopo la pubblicazione.

## Eseguire il mail merge con Aspose.Words

Il cuore della soluzione è un flusso a cinque passaggi che rispecchia lo snippet di codice qui sotto. Ogni passaggio è spiegato, seguito da un programma completo e eseguibile.

### Passo 1 – Caricare il modello Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Perché è importante*: Caricare il modello crea un oggetto `Document` in memoria che rappresenta il **documento Word di mail merge**. Se il file non viene trovato, Aspose.Words lancia una `FileNotFoundException`, quindi usare `Path.Combine` con `AppContext.BaseDirectory` garantisce un percorso affidabile.

### Passo 2 – Creare e popolare un `DataTable`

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

*Perché è importante*: Il `DataTable` funge da sorgente dati per l'operazione di **riempimento del modello Word**. I nomi delle colonne devono corrispondere esattamente ai nomi dei campi di merge nel modello; altrimenti, il campo rimane invariato nell'output.

### Passo 3 – Eseguire il mail‑merge

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Quando **esegui il mail merge**, Aspose.Words itera su ogni `DataRow`, sostituisce i campi di merge corrispondenti e scrive il risultato nuovamente in `doc`. Il metodo lancia un `ArgumentException` se qualche nome di colonna non esiste nel modello, aiutandoti a rilevare le discrepanze in anticipo.

### Passo 4 – Salvare il risultato unito

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Salvare il documento scrive l'output del **automate word merge** su disco. Il file risultante contiene un unico documento continuo con tutte le righe unite in sequenza. Se ti servono file separati per ogni riga, puoi iterare sulle righe e clonare il modello per ogni iterazione (vedi la sezione “Scenario avanzato” più sotto).

### Passo 5 – Verificare l'operazione

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Il messaggio nella console conferma che il merge è riuscito e indica dove trovare il file.

## Caricare un modello Word – migliori pratiche

* **Assoluti vs. percorsi relativi** – Usa `Path.Combine(AppContext.BaseDirectory, "template.docx")` per una distribuzione affidabile.  
* **Encoding** – Il modello deve essere un valido Open XML `.docx`. I file binari `.doc` sono supportati ma potrebbero richiedere una conversione.  
* **Protezione in sola lettura** – Se il modello è in sola lettura, Aspose.Words lo carica comunque, ma assicurati che il percorso di output punti a una posizione scrivibile.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Riempire il modello Word con dati dinamici

Oltre a un semplice `DataTable`, puoi fornire una collezione di oggetti CLR tradizionali. Aspose.Words mappa automaticamente i nomi delle proprietà ai campi di merge.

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

Questo approccio risulta più naturale quando i dati provengono da un ORM come Entity Framework.

## Automatizzare il word merge per lavori batch

Quando devi generare migliaia di lettere personalizzate ogni notte, incapsula la logica di merge in un servizio in background o in una Azure Function programmata. Punti chiave:

* **Riutilizzare il modello** – Caricalo una sola volta, poi clonalo per ogni iterazione per evitare I/O ripetuto.  
* **Stream dell'output** – Usa `MemoryStream` per evitare I/O su disco quando il risultato è inviato direttamente via email o a storage cloud.  
* **Gestire i campi mancanti** – Imposta `doc.MailMerge.UseNonMergeFields = true` per mantenere intatti i campi sconosciuti, oppure registrali per una correzione successiva.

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

## Esempio completo eseguibile

Copia il codice qui sotto in un nuovo progetto console `.NET 6`, aggiungi il pacchetto NuGet `Aspose.Words` e posiziona un file `template.docx` nella radice del progetto.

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

**Output previsto**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Apri `merged.docx` – vedrai due lettere, una per **John Doe** e un'altra per **Jane Smith**, ciascuna con i campi di merge sostituiti di conseguenza.

## Domande comuni e gestione dei casi limite

| Question | Answer |
|----------|--------|
| *Cosa succede se un campo di merge è mancante nel modello?* | `doc.MailMerge.Execute` lancia un `ArgumentException`. Convalida prima i nomi delle colonne, oppure imposta `doc.MailMerge.UseNonMergeFields = true` per ignorare i campi mancanti. |
| *Posso unire immagini o contenuti ricchi?* | Sì. Implementa `doc.MailMerge.FieldMergingCallback` e chiama `DocumentBuilder.InsertImage` all'interno del callback. |
| *Come genero file separati per riga?* | Itera su `DataTable.Rows`, clona il `Document` originale per ogni riga, esegui il merge per quella singola riga e chiama `Save` con un nome file unico. |
| *Il merge è thread‑safe?* | La classe `Document` **non** è thread‑safe. Crea un'istanza `Document` separata per ogni thread o proteggi il merge con un lock. |

## Conclusione

Ora sai come **eseguire il mail merge** in C# caricando un modello Word, riempiendolo con i dati e **automatizzando il word merge** sia per scenari a documento singolo sia batch. Da qui puoi sperimentare callback personalizzate per le immagini, trasmettere lo stream di output a servizi cloud, o integrare la logica in worker in background per la generazione di documenti su larga scala. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come eseguire il Mail Merge e convertire DOCX in PDF in C# – Guida completa Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Spostare al campo di merge in documento Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Inserire documento in Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}