---
category: general
date: 2026-12-01
description: Scopri come raggruppare le forme in Word con Aspose.Words C#. Questa
  guida passo passo copre la creazione delle forme, il raggruppamento e il salvataggio
  del documento.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: it
lastmod: 2026-12-01
og_description: Come raggruppare forme in Word usando Aspose.Words C#. Segui questo
  tutorial per creare rettangoli, cerchi e raggrupparli programmaticamente.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Come raggruppare le forme in Word con Aspose.Words – guida completa C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Come raggruppare le forme in Word con Aspose.Words C#
url: /it/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come raggruppare forme in Word usando Aspose.Words C#

Se hai bisogno di **raggruppare forme in Word** per un report, un volantino o un documento automatizzato, questa guida ti fornisce una soluzione pronta all'uso. Utilizzando l'API Aspose.Words C# puoi creare qualsiasi combinazione di rettangoli, ellissi o disegni personalizzati e poi raggrupparli in un'unica forma di gruppo che si comporta come un'unità.

Raggruppare le forme semplifica il posizionamento, il ridimensionamento e l'applicazione di formattazioni collettive—esattamente quello che ti aspetti quando selezioni manualmente più oggetti nell'interfaccia di Word. Nelle sezioni seguenti percorreremo ogni passaggio, spiegheremo perché ogni chiamata è importante e mostreremo il codice completo e eseguibile.

Vedrai anche come la funzionalità **Aspose.Words shape grouping** si integra con l'**API C# Word shape**, come utilizzare il metodo **InsertGroupShape** e cosa considerare per i casi limite, come gruppi annidati o formati di documento diversi.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 (o successivo) installato – Aspose.Words supporta .NET Standard 2.0+.
* Una licenza valida di Aspose.Words (o una chiave di valutazione gratuita) per evitare filigrane.
* Visual Studio 2022 (o qualsiasi IDE C#) per compilare ed eseguire il campione.
* Familiarità di base con la sintassi C# e il modello a oggetti di Word.

Non sono richiesti pacchetti NuGet aggiuntivi oltre a `Aspose.Words`.

## Passo 1: Configurare il progetto e importare i namespace

Crea un nuovo progetto console e aggiungi il pacchetto Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Quindi apri `Program.cs` e aggiungi le direttive `using` richieste:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Questi namespace espongono l'**API C# Word shape** che ti permette di costruire, posizionare e raggruppare forme.

## Passo 2: Creare un documento vuoto e un DocumentBuilder

Un `Document` rappresenta il file Word, mentre un `DocumentBuilder` fornisce un'interfaccia fluida per inserire contenuti.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Perché è importante*: il builder traccia il punto di inserimento, quindi qualsiasi forma tu aggiunga apparirà dove il cursore è attualmente posizionato.

## Passo 3: Definire le singole forme

### 3.1 Forma rettangolare

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Forma circolare (ellisse)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Perché è importante*: impostare `Left` posiziona il cerchio rispetto all'origine del rettangolo, determinando come le due forme si sovrappongono una volta raggruppate.

## Passo 4: Raggruppare le forme insieme

Aspose.Words fornisce il metodo `InsertGroupShape`, che accetta un array di oggetti `Shape` e restituisce una nuova `Shape` genitore che li contiene.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Cosa fa il gruppo

* Tutte le forme figlie si muovono insieme quando trascini il gruppo in Word.
* Ridimensionare il gruppo scala proporzionalmente ciascuna figlia.
* Puoi comunque accedere ai singoli membri tramite `group.GetChildNodes(NodeType.Shape, true)` se in seguito ti serve un controllo più fine.

## Passo 5: Salvare il documento

Infine, scrivi il documento su disco. Puoi scegliere qualsiasi formato supportato (`.docx`, `.pdf`, `.html`, ecc.). Qui salviamo come documento Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Quando apri `GroupShapeExample.docx` in Microsoft Word, vedrai un rettangolo con un cerchio che lo sovrappone parzialmente, entrambi bloccati all'interno di un unico gruppo.

## Esempio completo, eseguibile

Di seguito trovi il programma completo che puoi copiare, incollare ed eseguire senza modifiche (eccetto la licenza, se ne possiedi una).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Output previsto

L'esecuzione del programma stampa una riga di conferma simile a:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

L'apertura del file `.docx` generato mostra le forme raggruppate esattamente come descritto.

## Domande frequenti e gestione dei casi limite

| Domanda | Risposta |
|----------|----------|
| **Posso raggruppare più di due forme?** | Sì. Passa qualsiasi numero di oggetti `Shape` a `InsertGroupShape`. |
| **E se ho bisogno di gruppi annidati?** | Crea un gruppo, poi tratta quel gruppo come una forma e passalo a un'altra chiamata `InsertGroupShape`. |
| **Il gruppo funziona nelle versioni più vecchie di Word (es. Word 2003)?** | Aspose.Words salva il gruppo usando lo schema Office Open XML, supportato da Word 2007+. Per file legacy `.doc` devi prima convertire il documento nel formato più recente. |
| **Come posso separare il gruppo programmaticamente?** | Itera su `group.GetChildNodes(NodeType.Shape, true)` e reinserisci ciascun figlio nel documento, quindi rimuovi la forma di gruppo. |
| **C'è un impatto sulle prestazioni con molti gruppi?** | Il raggruppamento di per sé è poco costoso; le preoccupazioni di performance emergono solo quando si gestiscono migliaia di forme, caso in cui conviene semplificare il layout. |

## Suggerimenti professionali per un raggruppamento robusto

* **Imposta `WrapType`** su ogni forma figlia se hai bisogno di un comportamento specifico di avvolgimento del testo dopo il raggruppamento.
* **Usa `RelativeHorizontalPosition`** e `RelativeVerticalPosition` per rendere il gruppo reattivo ai margini della pagina o alle colonne.
* **Applica un riempimento trasparente** (`FillColor = System.Drawing.Color.Transparent`) al gruppo se non vuoi che alcun colore di sfondo interferisca con il contenuto sottostante.
* **Licenza anticipata**: chiama `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` prima di creare qualsiasi documento per evitare le filigrane di valutazione.

## Conclusione

In questo tutorial hai imparato **come raggruppare forme in Word** usando la libreria Aspose.Words C#. Abbiamo coperto la creazione di forme individuali, il loro posizionamento, l'uso del **metodo InsertGroupShape** e il salvataggio del risultato. Con il codice fornito ora puoi automatizzare la creazione di diagrammi complessi, generare template brandizzati o costruire report dinamici che mantengono insieme le grafiche correlate.

Prosegui esplorando argomenti correlati come **l'aggiunta di testo a una forma raggruppata**, **l'applicazione di effetti di animazione**, o **l'esportazione del documento raggruppato in PDF**—tutto realizzabile con la stessa **API Aspose.Words shape grouping**.

Buona programmazione, e sentiti libero di sperimentare con forme, colori e gerarchie di gruppi diversi per soddisfare le tue esigenze di automazione documentale!

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API e a esplorare approcci alternativi nei tuoi progetti.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}