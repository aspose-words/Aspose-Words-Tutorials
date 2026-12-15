---
category: general
date: 2026-11-28
description: Impara come inserire un pulsante di comando ActiveX in un documento Word
  usando C#. Aggiungi il pulsante di comando, imposta la didascalia del pulsante e
  genera un pulsante interattivo con Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: it
lastmod: 2026-11-28
og_description: Come inserire un pulsante di comando ActiveX in un documento Word
  usando C#. Segui la guida passo‑passo per aggiungere un pulsante, impostarne la
  didascalia e generare un pulsante interattivo.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Come inserire un pulsante ActiveX in un documento Word (C#) – guida completa
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Come inserire un pulsante ActiveX in un documento Word (C#)
url: /it/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Come inserire un pulsante ActiveX in un documento Word (C#)

Se devi sapere **come inserire ActiveX** controlli in un file Word, questa guida ti mostra i passaggi esatti con Aspose.Words per .NET. **Aggiungerai un pulsante di comando**, **imposterai la didascalia del pulsante**, e **genererai un pulsante interattivo** che funziona quando il documento viene aperto.

Creare un pulsante interattivo in un documento Word è utile per moduli, modelli o qualsiasi scenario in cui gli utenti finali devono attivare una macro o un'azione esterna. Le sezioni seguenti ti guidano attraverso ogni dettaglio, dalla configurazione del progetto al test del file *.docx* finale.

## Prerequisiti

Prima di iniziare, assicurati di avere:

- .NET 6.0 SDK o versioni successive installate  
- Visual Studio 2022 (o qualsiasi IDE che supporti C#)  
- Una licenza attiva di Aspose.Words per .NET (la versione di prova gratuita è valida per la valutazione)  
- Familiarità di base con C# e i concetti dei documenti Word  

Non sono necessari pacchetti NuGet aggiuntivi oltre a **Aspose.Words**.

## Passo 1: Configurare Aspose.Words nel tuo progetto

1. Crea un nuovo progetto console:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Aggiungi il pacchetto Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Apri il file `Program.cs` generato; scriverai tutto il codice lì per semplicità.

> **Suggerimento:** Se possiedi una licenza a pagamento, chiama `License license = new License(); license.SetLicense("Aspose.Words.lic");` all'inizio di `Main` per evitare le filigrane di valutazione.

## Passo 2: Creare un nuovo documento vuoto

La prima parte di **come inserire ActiveX** è avere un oggetto `Document` con cui lavorare.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` posiziona il cursore, inserisce testo, immagini e, soprattutto per noi, controlli ActiveX.

## Passo 3: Aggiungere un pulsante di comando (passo “aggiungi pulsante di comando”)

I controlli ActiveX vengono inseriti tramite il metodo `InsertForms2OleControl`. Qui posizioniamo un **pulsante di comando** in una posizione specifica della pagina.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Il valore enum `OleControlType.CommandButton` indica ad Aspose.Words di creare un pulsante che può generare eventi di click quando il documento viene aperto in Word.

## Passo 4: Impostare la didascalia del pulsante (passo “imposta didascalia pulsante”)

Un pulsante senza etichetta è confuso. Usa la proprietà `Caption` per definire il testo che gli utenti vedono.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Puoi anche regolare altre proprietà visive come `ForeColor`, `BackColor` o `Font`. Queste proprietà fanno parte della classe `Forms2OleControl` e si comportano come i controlli standard di WinForms.

## Passo 5: Salvare il documento contenente il pulsante

Ora che il pulsante è configurato, salva il documento su disco.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Quando apri `CommandButton.docx` in Microsoft Word, vedrai un pulsante cliccabile etichettato **Click Me!**. Se la sicurezza delle macro lo consente, cliccando il pulsante verrà attivata l'Azione predefinita (che potrai successivamente collegare a una macro VBA).

## Passo 6: Generare un pulsante interattivo – testare il risultato

Per confermare che il pulsante sia davvero interattivo:

1. Apri il file salvato in Microsoft Word.  
2. Se la **Design Mode** è disattivata, vedrai un pulsante normale che può essere cliccato.  
3. Passa alla **Design Mode** (Sviluppatore → Design Mode) per modificare le sue proprietà o assegnare una macro.

> **Perché funziona:** Il controllo ActiveX è memorizzato come oggetto OLE all'interno del pacchetto *.docx*. Word interpreta i dati OLE e rende il controllo a runtime, fornendoti un elemento UI vivo e interattivo.

## Problemi comuni quando si impara a inserire ActiveX

| Sintomo | Causa | Soluzione |
|---------|-------|-----------|
| Il pulsante non appare in Word | Le coordinate del rettangolo sono al di fuori dei margini della pagina | Usa `builder.PageSetup` per recuperare le dimensioni della pagina e mantieni il rettangolo all'interno di esse |
| La didascalia è vuota | La proprietà `Caption` è impostata dopo il salvataggio del documento | Imposta sempre `Caption` **prima** di chiamare `doc.Save` |
| Avviso di sicurezza all'apertura | Impostazioni di sicurezza macro/ActiveX di Word | Istruisci gli utenti ad abilitare i controlli ActiveX per la posizione del documento, o firma digitalmente il documento |
| Il controllo appare distorto | Rapporto larghezza/altezza errato | Regola i valori di `RectangleF` per mantenere un rapporto d'aspetto corretto (ad es., 120 × 30 punti) |

## Codice sorgente completo – creare un pulsante in un documento Word in un unico file

Di seguito trovi il programma completo e eseguibile che dimostra **come inserire ActiveX**, **aggiungere un pulsante di comando**, **impostare la didascalia del pulsante** e **generare un pulsante interattivo**. Salvalo come `Program.cs` ed esegui `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Output previsto:** Dopo aver eseguito il programma, la console stampa il percorso del file e aprendo il `CommandButton.docx` generato vedrai un pulsante etichettato **Click Me!** posizionato a 100 pt dal bordo sinistro e superiore della pagina.

## Estendi la soluzione – prossimi passi

Ora che sai **come inserire ActiveX** e hai un esempio funzionante di **creare un pulsante in un documento Word**, puoi esplorare:

- **Assegnare una macro VBA** al pulsante (`commandButton.OnClick = "MyMacro"` tramite l'editor di macro di Word)  
- **Aggiungere altri controlli ActiveX** come `CheckBox`, `ComboBox` o `TextBox` (cambia l'enum `OleControlType`)  
- **Stilizzare il pulsante**


## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}