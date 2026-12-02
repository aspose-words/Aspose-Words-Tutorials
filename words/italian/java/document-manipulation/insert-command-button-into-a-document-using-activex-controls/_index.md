---
category: general
date: 2026-12-01
description: Inserisci un pulsante di comando in un documento con ActiveX. Scopri
  come aggiungere un pulsante interattivo, impostare il testo del pulsante e aggiungere
  il controllo ActiveX in pochi passaggi.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: it
lastmod: 2026-12-01
og_description: Inserisci pulsante di comando usando i controlli ActiveX. Questa guida
  mostra come aggiungere un pulsante interattivo, impostare il testo del pulsante
  e aggiungere rapidamente un controllo ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Inserire pulsante di comando con ActiveX – guida passo passo
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Inserire un pulsante di comando in un documento usando i controlli ActiveX
url: /it/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Inserire un pulsante di comando in un documento usando i controlli ActiveX

Se hai bisogno di **insert command button** in un documento, questo tutorial mostra l'intero processo. Vedrai come aggiungere un pulsante interattivo, impostare la sua didascalia e incorporare il controllo ActiveX con poche righe di codice.

Molti sviluppatori si chiedono **how to add button** oggetti in un layout in stile Word senza aprire l'interfaccia completa. Alla fine di questa guida avrai uno snippet riutilizzabile che funziona con qualsiasi libreria builder compatibile OLE e comprenderai le insidie relative a dimensionamento, posizionamento e gestione della didascalia.

## Prerequisiti

* Un progetto .NET che targetizza .NET 6 o versioni successive (il codice funziona anche su .NET Framework 4.8).  
* Un riferimento alla libreria di creazione documenti che espone `builder.insertForms2OleControl`.  
* Familiarità di base con C# e i concetti OLE/ActiveX.

Non sono richiesti pacchetti NuGet aggiuntivi oltre alla libreria builder stessa.

## Inserire un pulsante di comando con il document builder

Il primo passo è chiamare il metodo `insertForms2OleControl` del builder. Questo metodo crea un controllo OLE di tipo **CommandButton** e restituisce un'istanza `Forms2OleControl` che puoi configurare ulteriormente.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Perché funziona:**  
`InsertForms2OleControl` registra il controllo come oggetto OLE, che il documento host tratta come qualsiasi altro elemento incorporato. Il metodo restituisce un wrapper tipizzato (`Forms2OleControl`) che espone proprietà come `Caption`, `Enabled` e hook di eventi.

## Aggiungere un pulsante interattivo al layout

Dopo che il controllo è presente nel documento, potresti volerlo rendere visivamente distinto o aggiungere comportamenti UI aggiuntivi. Il builder tipicamente fornisce metodi per impostare le proprietà direttamente sull'oggetto restituito.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Consiglio professionale:** Quando prevedi di distribuire il documento a utenti che potrebbero avere impostazioni DPI dello schermo diverse, preferisci le unità in punti (come mostrato) invece dei valori in pixel. Questo garantisce che il pulsante si scala correttamente su tutti i dispositivi.

## Impostare il testo del pulsante (didascalia)

Uno dei requisiti più comuni è **set button text** affinché gli utenti sappiano cosa fa il controllo. La proprietà `Caption` controlla l'etichetta visibile sul CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Se in seguito devi cambiare la didascalia in base a condizioni di runtime, assegna semplicemente una nuova stringa a `Caption`. La modifica viene persa nel flusso OLE, così il documento riflette il nuovo testo al prossimo appertura.

## Aggiungere un controllo ActiveX – considerazioni finali

Quando **add activex control** oggetti, tieni presente quanto segue:

| Considerazione                | Raccomandazione                                            |
|------------------------------|-----------------------------------------------------------|
| Impostazioni di sicurezza    | Assicurati che l'applicazione host si fidi del controllo ActiveX.   |
| Compatibilità                | Testa sulla versione più vecchia di Office che intendi supportare. |
| Gestione eventi              | La maggior parte dei builder ti permette di collegare eventi VBA o .NET dopo l'inserimento. |
| Serializzazione              | Salva il documento dopo ogni modifica per evitare perdita di dati. |

Di seguito trovi una versione compatta che combina tutti i passaggi in un unico metodo che puoi riutilizzare in tutto il progetto:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**How to add button** usando l'helper:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Eseguendo il programma si crea un documento che contiene un CommandButton completamente funzionale pronto per l'interazione dell'utente.

## Output previsto

Quando apri il documento generato in un host compatibile (ad esempio Microsoft Word), dovresti vedere:

* Un pulsante rettangolare posizionato a 200 pt dal bordo sinistro e 100 pt dal bordo superiore.  
* La dimensione del pulsante è 150 pt × 50 pt.  
* L'etichetta mostra **Click Me** (o qualsiasi didascalia tu abbia fornito).  

Cliccando il pulsante verrà attivata l'azione predefinita (di solito un segnaposto macro) a meno che non colleghi codice evento personalizzato.

## Problemi comuni e come evitarli

| Sintomo                              | Causa                              | Soluzione |
|--------------------------------------|------------------------------------|-----------|
| Il pulsante appare come una casella vuota       | L'applicazione host blocca ActiveX   | Regola le impostazioni di sicurezza o firma il controllo. |
| La didascalia non viene visualizzata                | Proprietà errata (`Text` vs `Caption`) | Usa `Caption` per i controlli CommandButton. |
| Il pulsante è disallineato                  | Mescolare unità pixel e punti       | Usa i punti; il builder si aspetta i punti. |

## Prossimi passi

* Azioni **Add interactive button** collegando il controllo a una macro VBA o a un gestore di eventi .NET.  
* Esplora altri controlli ActiveX (ad es., `CheckBox`, `ComboBox`) usando lo stesso modello `InsertForms2OleControl`.  
* Se devi **add interactive button** su più pagine, incapsula la logica di inserimento in una classe di utilità come mostrato sopra.

---

### Conclusione

Ora sai come **insert command button** in un documento, **add interactive button** funzionalità, **set button text**, e aggiungere correttamente **add activex control** usando uno snippet C# semplice. Sperimenta con diverse dimensioni, didascalie e associazioni di eventi per adattare il pulsante al flusso di lavoro della tua applicazione.

Buon coding, e sentiti libero di condividere le tue varianti nei commenti!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}