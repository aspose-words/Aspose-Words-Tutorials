---
category: general
date: 2026-12-01
description: Impara come utilizzare le forme personalizzate di Word in C# per inserire
  una forma rettangolare, raggruppare più forme e nascondere una forma di Word in
  un documento Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: it
lastmod: 2026-12-01
og_description: Le forme personalizzate di Word in C# ti consentono di inserire una
  forma rettangolare, raggruppare più forme e nascondere la forma di Word con poche
  righe di codice.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Word con forme personalizzate in C# – inserire, raggruppare e nascondere
  le forme
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Come lavorare con forme personalizzate di Word in C#
url: /it/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come lavorare con forme personalizzate in Word con C#

Se devi lavorare con forme personalizzate in un file .docx, questa guida ti mostra l’intero processo. Imparerai come inserire una forma rettangolare, raggruppare più forme e nascondere una forma Word usando Aspose.Words per .NET.

Creare e gestire forme nei documenti Word spesso sembra un’attività UI separata, ma il controllo programmatico ti offre risultati ripetibili e automatizzati. Questo tutorial copre tutto ciò di cui hai bisogno, dalla configurazione del progetto a un esempio completamente eseguibile.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* .NET 6.0 SDK o versioni successive installate  
* Visual Studio 2022 (o qualsiasi IDE che supporti .NET)  
* Una licenza di Aspose.Words per .NET (la versione di prova gratuita è sufficiente per i test)  

Hai inoltre bisogno di un riferimento al pacchetto NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Creare forme personalizzate in Word con C#

Il primo passo è creare un nuovo oggetto `Document` e un `DocumentBuilder`. Il builder fornisce metodi per posizionare forme ovunque nel documento.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

La classe `Document` rappresenta l’intero file .docx, mentre `DocumentBuilder` funziona come un cursore che ti permette di aggiungere paragrafi, tabelle e forme.

## Inserire una forma rettangolare

Per dimostrare **inserire forma rettangolare**, chiama `InsertShape` con `ShapeType.Rectangle`. Il metodo accetta il tipo di forma e la sua larghezza/altezza in punti (1 pt = 1/72 inch).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Il rettangolo ora vive nella pagina corrente. Puoi spostarlo in seguito modificando le proprietà `Left` e `Top` se necessario.

## Inserire una forma ellittica (opzionale)

Un compagno comune del rettangolo è un’ellisse. L’aggiunta di un’ellisse segue lo stesso schema.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Entrambe le forme sono oggetti indipendenti che puoi manipolare singolarmente.

## Raggruppare più forme

Quando vuoi trattare diverse forme come un’unica unità, **come raggruppare forme** creando un `GroupShape`. Il gruppo agisce come un contenitore; qualsiasi trasformazione applicata al gruppo influisce su tutte le forme figlie.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

A questo punto il rettangolo e l’ellisse sono **raggruppati** insieme. Puoi ruotare, ridimensionare o spostare il gruppo nel suo complesso.

## Nascondere una forma Word

A volte è necessario che una forma esista nella struttura del documento ma rimanga invisibile al lettore. La proprietà `Hidden` implementa **nascondere forma Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Quando `Hidden` è `true`, la forma non appare nel documento renderizzato, ma rimane nell’XML. Questo è utile per memorizzare metadati o segnaposti che successivamente rivelerai programmaticamente.

## Salvare il documento contenente le forme raggruppate

Infine, scrivi il documento su disco. Il file conterrà il gruppo nascosto, che puoi verificare aprendo il documento in Microsoft Word e attivando “Mostra testo nascosto” (File → Opzioni → Visualizzazione).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

L’esecuzione del programma crea `GroupedShapes.docx` nella cartella di output. L’apertura del file non mostra forme visibili perché il gruppo è nascosto, ma l’XML fa ancora riferimento al rettangolo e all’ellisse.

![Esempio di forme personalizzate in Word](https://example.com/images/custom-shapes-word.png "Esempio di forme personalizzate in Word")

*Lo screenshot illustra il gruppo nascosto (visibile solo quando il testo nascosto è abilitato).*

## Varianti comuni e casi limite

### Aggiungere più di due forme

Puoi aggiungere un numero qualsiasi di forme a un `GroupShape`. Basta chiamare `groupShape.AppendChild` per ogni nuova forma. Tieni presente che ogni figlio deve essere creato con la stessa istanza di `DocumentBuilder`; altrimenti otterrai un `ArgumentException`.

### Modificare la visibilità dopo il salvataggio

Se devi rivelare una forma nascosta in seguito, carica il documento, individua il gruppo e imposta `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Posizionare le forme rispetto al testo

Per impostazione predefinita, le forme inserite sono ancorate al paragrafo in cui è posizionato il builder. Per ancorarle a una pagina o a un margine specifici, regola le proprietà `RelativeHorizontalPosition` e `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibilità con versioni Word più vecchie

Aspose.Words scrive il formato Open XML moderno, che Word 2007 e versioni successive possono leggere. Se devi supportare Word 2003, salva il documento come `.doc` anziché `.docx`. Le API delle forme rimangono le stesse.

## Consigli pratici

* **Suggerimento professionale:** Imposta `Shape.WrapType = WrapType.None` quando vuoi che la forma fluttui sopra il testo senza influire sul layout.  
* **Attenzione a:** Aggiungere una forma a un gruppo che contiene già la stessa istanza di forma genererà un `InvalidOperationException`. Crea sempre una nuova forma prima di aggiungerla.  
* **Nota sulle prestazioni:** Raggruppare molte forme può aumentare la dimensione del file perché la geometria di ciascuna forma viene memorizzata separatamente. Se ti serve solo un composito visivo, considera di disegnare una singola forma con un percorso complesso invece di un gruppo.

## Elenco completo del codice sorgente

Di seguito trovi il programma completo, pronto per l’esecuzione. Copialo in un nuovo progetto console, ripristina il pacchetto NuGet e avvialo.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

L’esecuzione del programma produce `GroupedShapes.docx`. L’apertura del file in Word non mostra forme visibili a meno che il testo nascosto non sia visualizzato, confermando che **nascondere forma Word** ha funzionato come previsto.

## Conclusione

Ora sai come usare **forme personalizzate in Word** con C# per inserire una forma rettangolare, **raggruppare più forme** e **nascondere una forma Word** quando necessario. L’esempio completo dimostra un flusso di lavoro pratico che puoi adattare a scenari più complessi di generazione di documenti, come diagrammi dinamici, segnaposti per dati futuri o template interattivi.

**Passi successivi**

* Esplora altri tipi di forma come `ShapeType.Polygon` o `ShapeType.Line`.  
* Combina forme raggruppate con controlli di contenuto per creare template riutilizzabili.  
* Impara a esportare il documento in PDF mantenendo le proprietà delle forme.

Sentiti libero di sperimentare con il codice, modificare le dimensioni o aggiungere testo all’interno delle forme. Padroneggiare le forme personalizzate in Word apre la porta a un’automazione sofisticata che va oltre il semplice testo. Buon coding!

## Cosa dovresti imparare dopo?


I tutorial seguenti coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell’API e a esplorare approcci alternativi di implementazione nei tuoi progetti.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}