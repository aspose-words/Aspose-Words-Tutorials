---
category: general
date: 2026-11-28
description: Scopri come aggiungere controlli ActiveX in C# — inserisci un controllo
  ActiveX, aggiungi un pulsante di comando e salva il documento come DOCX. Guida passo‑passo
  per file Word interattivi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: it
lastmod: 2026-11-28
og_description: Come aggiungere controlli ActiveX in C# — inserire un controllo ActiveX,
  aggiungere un pulsante di comando e salvare il documento come DOCX. Segui questa
  guida completa per file Word interattivi.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Come aggiungere controlli ActiveX a un documento Word con C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Come aggiungere controlli ActiveX a un documento Word con C#
url: /it/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come aggiungere controlli ActiveX a un documento Word con C#

Se hai bisogno di **how to add activex** a un file Microsoft Word, questa guida ti mostra i passaggi esatti. Vedrai come inserire un controllo ActiveX, aggiungere un pulsante di comando e infine **save document as docx** senza uscire dall'IDE.

Aggiungere un pulsante interattivo a un documento Word è una necessità comune quando vuoi che gli utenti attivino macro o processi esterni direttamente dal file. Nelle sezioni seguenti copriamo tutto ciò di cui hai bisogno—inclusi i prerequisiti, un elenco completo di codice e consigli per gestire i casi limite.

## Prerequisiti

* .NET 6.0 o versioni successive (l'esempio funziona con .NET Core e .NET Framework)
* Una licenza per **Aspose.Words for .NET** (la versione di prova gratuita è valida per la valutazione)
* Visual Studio 2022 o qualsiasi editor compatibile con C#
* Familiarità di base con C# e il modello a oggetti di Word

> **Suggerimento professionale:** Installa il pacchetto NuGet Aspose.Words con `dotnet add package Aspose.Words` per evitare la gestione manuale dei DLL.

## Passo 1: Configura il progetto e importa i namespace

Crea una nuova applicazione console e aggiungi le direttive `using` richieste. Questo passaggio prepara l'ambiente per lavorare con i documenti Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Il namespace `Aspose.Words` fornisce le classi `Document`, `DocumentBuilder` e `Forms2OleControl` che utilizzeremo per **insert activex control**.

## Passo 2: Crea un documento Word vuoto

La prima riga operativa del tutorial crea un nuovo oggetto documento vuoto. Questo oggetto rappresenta l'intero file `.docx` in memoria.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Creare un nuovo `Document` garantisce che nessuna formattazione nascosta interferisca con il controllo ActiveX che aggiungeremo in seguito.

## Passo 3: Inizializza un DocumentBuilder

`DocumentBuilder` è l'API fluente di Aspose.Words per inserire contenuti. Inizializzarlo collega il builder al documento appena creato.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Avere un builder ci permette di posizionare il cursore, aggiungere paragrafi e, soprattutto, **add interactive button** elementi.

## Passo 4: Inserisci un pulsante di comando ActiveX

Ora aggiungiamo effettivamente **add command button**—il controllo ActiveX che appare come un pulsante cliccabile all'interno di Word. Il metodo `InsertForms2OleControl` restituisce un oggetto `Forms2OleControl` che possiamo configurare.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Il valore enum `Forms2OleControlType.CommandButton` indica ad Aspose.Words di creare un pulsante di comando Windows standard. Se ti serve un controllo diverso (ad es., una casella di controllo), sostituisci l'enum di conseguenza.

### Perché usare Forms2OleControl?

* **Compatibilità** – I controlli ActiveX sono pienamente supportati da Microsoft Word su Windows.
* **Interattività** – Gli utenti possono fare clic sul pulsante per eseguire una macro, aprire un URL o eseguire un oggetto COM.
* **Portabilità** – Il controllo è memorizzato all'interno del pacchetto `.docx`, quindi il file rimane un unico documento autonomo.

## Passo 5: Configura la didascalia del pulsante

Un pulsante senza testo è confuso. Il metodo `SetCaption` definisce l'etichetta che l'utente finale vede.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Puoi anche regolare altre proprietà come dimensione, carattere o nome della macro. Per una demo rapida, la didascalia “Click Me” è sufficiente.

## Passo 6: Salva il documento come file DOCX

Infine, **save document as docx**. Il metodo `Save` scrive la rappresentazione in memoria su disco, incorporando il controllo ActiveX nel file.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Il file `ActiveXExample.docx` ora contiene un pulsante interattivo che funziona in Microsoft Word (solo Windows). Aprire il file in Word mostrerà un **add interactive button** cliccabile.

> **Nota:** Se apri il file generato su macOS o in Office Online, il controllo ActiveX apparirà disabilitato perché quelle piattaforme non supportano ActiveX.

## Esempio completo, eseguibile

Unendo tutti i pezzi, ecco un programma completo che puoi copiare, incollare ed eseguire:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Output previsto

L'esecuzione del programma stampa:

```
Document created successfully: ActiveXExample.docx
```

Quando apri `ActiveXExample.docx` in Microsoft Word (Windows), vedrai un pulsante con l'etichetta **Click Me**. Cliccarlo non fa nulla per impostazione predefinita perché non è associata alcuna macro, ma il controllo è pienamente funzionante e può essere collegato a una macro VBA in seguito.

## Varianti comuni e casi limite

| Scenario | Come gestirlo |
|----------|------------------|
| **Aggiungi una macro al pulsante** | Dopo aver inserito il controllo, usa il modello a oggetti Word (`Microsoft.Office.Interop.Word`) per assegnare un nome di macro tramite `commandButton.MacroName = "MyMacro"` (richiede interop COM). |
| **Cambia la dimensione del pulsante** | Chiama `commandButton.SetSize(width, height)` dove larghezza e altezza sono misurate in punti. |
| **Inserisci altri tipi di ActiveX** | Sostituisci `Forms2OleControlType.CommandButton` con `Forms2OleControlType.CheckBox`, `ComboBox`, ecc. |
| **Target piattaforme non‑Windows** | ActiveX è solo per Windows; considera l'uso dei controlli di contenuto (`InsertContentControl`) per interattività multipiattaforma. |
| **Più pulsanti in un unico documento** | Ripeti i passi 3‑5 per ogni pulsante, spostando il cursore del builder secondo necessità (`builder.Writeln();`). |

## Suggerimenti professionali per un'implementazione robusta

* **Dispose objects** – Avvolgi `Document` e `DocumentBuilder` in istruzioni `using` se lavori all'interno di un'applicazione più ampia per liberare rapidamente le risorse non gestite.
* **Version compatibility** – Aspose.Words 24.10+ supporta pienamente l'inserimento di ActiveX. Le versioni precedenti potrebbero richiedere una chiamata API diversa.
* **Testing** – Testa sempre il DOCX generato sulla versione di Word di destinazione perché le impostazioni di sicurezza possono bloccare i controlli ActiveX per impostazione predefinita.
* **Security** – Se distribuisci il documento all'esterno, firma la macro (se presente) e informa gli utenti che il file contiene componenti ActiveX.

## Conclusione

Ora sai **how to add activex** controlli a un documento Word usando C#. Il tutorial ha coperto la creazione di un documento, **insert activex control**, **add command button**, la personalizzazione della didascalia del pulsante e **save document as docx**. Con il codice completo e pronto all'uso puoi iniziare a costruire file Word interattivi per strumenti interni, report o moduli di inserimento dati.

### Prossimi passi

* Esplora gli eventi **add interactive button** collegando una macro VBA.
* Sostituisci il pulsante di comando con altri tipi di ActiveX come **insert activex control** → `Forms2OleControlType.CheckBox`.
* Combina i controlli ActiveX con i controlli di contenuto **Aspose.Words** per esperienze utente più ricche.
* Consulta la documentazione di Aspose.Words su [Campi modulo e oggetti OLE](https://docs.aspose.com/words/net/working-with-forms/) per personalizzazioni più approfondite.

Sentiti libero di sperimentare con il codice, adattarlo al tuo flusso di lavoro e condividere i risultati nei commenti!

## Cosa dovresti imparare dopo?

I tutorial seguenti trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API e a esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come aggiungere un controllo ActiveX in Word con C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Come aggiungere un pulsante di comando programmaticamente in un documento Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Crea un documento Word programmaticamente e aggiungi un pulsante ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}