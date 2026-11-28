---
category: general
date: 2026-11-28
description: Inserisci una forma usando DocumentBuilder in C# per creare forme raggruppate
  in un file DOCX. Segui questa guida passo‑passo di Aspose.Words con il codice completo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: it
lastmod: 2026-11-28
og_description: Inserisci una forma usando DocumentBuilder in C# per creare forme
  rettangolari raggruppate in un file DOCX. Scopri il codice completo, perché ogni
  passaggio è importante e come estenderlo.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Inserire una forma usando DocumentBuilder in C# – guida completa
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Come inserire una forma usando DocumentBuilder in C#
url: /it/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come inserire shape using DocumentBuilder in C#

Se hai bisogno di **insert shape using DocumentBuilder** in un file .docx, questo tutorial ti mostra esattamente come farlo con Aspose.Words for .NET. Che tu stia generando contratti, report o diagrammi personalizzati, imparerai a creare una group shape, aggiungere un rettangolo e salvare il risultato—tutto in poche righe concise di C#.

Lavorare con le forme diventa semplice una volta compresa la relazione tra **DocumentBuilder**, **GroupShape** e gli oggetti **Rectangle shape** individuali. Alla fine di questa guida avrai uno snippet di codice riutilizzabile, saprai perché ogni chiamata è necessaria e sarai pronto ad adattare il modello ad altri tipi di forma.

## Prerequisiti

* .NET 6.0 (o successivo) installato.
* Una licenza valida di Aspose.Words per .NET o una licenza di valutazione temporanea.
* Familiarità di base con C# e Visual Studio (o qualsiasi IDE preferisci).

Non sono richiesti pacchetti NuGet aggiuntivi oltre a `Aspose.Words`.

## Cosa copre il tutorial

* Creare un `Document` vuoto e un `DocumentBuilder`.
* Inserire una **group shape** che funge da contenitore.
* Aggiungere una **rectangle shape** al contenitore.
* Salvare il documento su disco.
* Estendere il modello ad altri tipi di forma.

Vedrai il programma completo e eseguibile e una breve discussione sullo scopo di ogni passaggio.

## Passo 1: Configurare il progetto e importare i namespace

Crea un nuovo progetto console e aggiungi il riferimento Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

In `Program.cs` importa i namespace richiesti:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

## Passo 2: Inizializzare il documento e DocumentBuilder

La prima cosa da fare quando vuoi **insert shape using DocumentBuilder** è creare un `Document` vuoto e collegargli un `DocumentBuilder`. Il builder fornisce metodi fluent per aggiungere contenuti, incluse le forme.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Perché è importante*: `Document` rappresenta l'intero file Word in memoria. `DocumentBuilder` è l'API principale per popolare quel documento. Senza un builder non è possibile chiamare `InsertShape` o `InsertGroupShape`.

## Passo 3: Inserire una group shape per fungere da contenitore

Una **group shape** raggruppa più oggetti di disegno in modo che si muovano e si ridimensionino insieme. Questo è utile per diagrammi compositi o quando vuoi trattare diverse forme come un'unica unità.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` restituisce un oggetto `GroupShape` posizionato nella posizione corrente del cursore. Puoi successivamente regolare la sua dimensione, posizione o rotazione.

## Passo 4: Inserire una rectangle shape e aggiungerla al gruppo

Ora aggiungiamo una **rectangle shape**—uno dei tipi di forma più comuni. Puoi sostituire `ShapeType.RECTANGLE` con qualsiasi altro `ShapeType` (ad es., `ELLIPSE`, `POLYLINE`) per creare grafiche diverse.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Perché usiamo `AppendChild`*: Il rettangolo è creato nella storia principale del documento, ma vogliamo che appartenga al gruppo. `AppendChild` sposta il rettangolo nella collezione interna del gruppo, garantendo che erediti le trasformazioni del gruppo.

Puoi anche impostare il colore di riempimento, lo stile della linea o il testo all'interno del rettangolo:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

## Passo 5: Salvare il documento

Infine, persisti il documento su disco. Il metodo `Save` scrive automaticamente il file DOCX, includendo tutte le forme raggruppate.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Quando apri il file generato in Microsoft Word, vedrai un unico oggetto raggruppato contenente un rettangolo azzurro chiaro etichettato “Demo”.

## Esempio completo, eseguibile

Di seguito trovi il programma completo che puoi copiare, incollare ed eseguire. Include tutti i passaggi sopra più alcuni commenti utili.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Output previsto

Eseguendo il programma si crea `GroupShape.docx`. Aprendo il file si vede:

* Un unico **group shape** contenente una **rectangle shape**.
* Il rettangolo è 100 pt × 50 pt, riempito di azzurro chiaro, con un bordo blu scuro e il testo “Demo”.
* Il gruppo può essere selezionato interamente e ridimensionato o ruotato, influenzando uniformemente il rettangolo.

## Estendere il modello

### Aggiungere più forme

Puoi aggiungere forme aggiuntive (ad es., `ShapeType.Ellipse`) allo stesso `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Cambiare il posizionamento del gruppo

Dopo aver aggiunto tutte le forme figlie, potresti voler spostare l'intero gruppo:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Utilizzare altri tipi di forma

Aspose.Words supporta molti valori `ShapeType`, come `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Sostituisci `ShapeType.Rectangle` con qualsiasi altro membro dell'enumerazione per ottenere visualizzazioni diverse.

## Problemi comuni e consigli professionali

| Problema | Perché accade | Soluzione |
|----------|----------------|-----------|
| Le forme appaiono nella pagina sbagliata | Il cursore del builder è stato spostato prima di inserire il gruppo | Chiama `builder.MoveToDocumentEnd()` o imposta `builder.CurrentParagraph` prima di `InsertGroupShape`. |
| Il gruppo non contiene la forma | Hai chiamato `InsertShape` dopo il gruppo ma hai dimenticato `AppendChild` | Usa sempre `groupShape.AppendChild(shape)` per allegare la forma al gruppo. |
| Il file salvato è corrotto | Manca la licenza, il che porta a filigrane di valutazione che troncano il file | Applica una licenza valida (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusione

Ora sai come **insert shape using DocumentBuilder** per creare grafiche raggruppate in un documento Word con C#. La soluzione completa crea un `GroupShape`, aggiunge una `Rectangle shape`, ne personalizza l'aspetto e salva il file. Da qui puoi sperimentare altri tipi di forma, più gruppi o posizionamento dinamico per soddisfare le tue esigenze di generazione di documenti.

*Passi successivi*: Esplora le trasformazioni della **group shape** (rotazione, ridimensionamento), incorpora **pictures** all'interno dei gruppi, o genera diagrammi a flusso combinando diverse forme. Tutto ciò si basa sugli stessi fondamenti di **Aspose.Words DocumentBuilder** mostrati qui.

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}