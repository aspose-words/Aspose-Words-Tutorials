---
category: general
date: 2026-12-20
description: Crea un documento Word vuoto in Java con Aspose.Words e impara come inserire
  un pulsante di comando ActiveX, impostare le dimensioni del pulsante e salvare il
  file.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: it
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /it/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crea un documento Word vuoto e aggiungi un pulsante ActiveX in Java

Se hai bisogno di **creare un documento Word vuoto** in Java, questa guida ti mostra come farlo usando Aspose.Words. Imparerai anche **come inserire un pulsante ActiveX**, configurarne le dimensioni e salvare il file finale. I passaggi funzionano con qualsiasi JDK recente e con la versione di prova gratuita di Aspose.Words per Java.

Creare un file Word programmaticamente ti evita la formattazione manuale e consente la generazione automatica di report. Alla fine di questo tutorial avrai un file `.docx` che contiene un pulsante di comando ActiveX etichettato “Click Me”.

## Prerequisiti

- Java 17 o versioni successive installato
- Maven o Gradle per la gestione delle dipendenze
- Una licenza Aspose.Words per Java (o la versione di valutazione)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Conoscenze di base della programmazione Java

> **Consiglio professionale:** Quando esegui l'esempio per la prima volta, Aspose.Words scrive un file di licenza temporaneo. Mantieni il file accanto al tuo JAR compilato per evitare avvisi di valutazione.

## Crea un documento Word vuoto con Aspose.Words

Il primo passo è istanziare un oggetto `Document`. Un `Document` vuoto rappresenta un nuovo file Word che non contiene paragrafi, tabelle o altri elementi.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` fornisce un'API fluida per aggiungere contenuti, inserire controlli e navigare nell'albero del documento. A questo punto il file è ancora in memoria; nulla è stato scritto su disco.

## Come inserire un pulsante ActiveX nel documento Word

Aspose.Words espone la classe `Forms2OleControl` per lavorare con i controlli ActiveX legacy. La chiamata seguente crea un controllo **CommandButton** e posiziona il cursore nel punto di inserimento.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Il metodo `insertForms2OleControl` restituisce un handle che puoi configurare prima di salvare il documento. Questo è il fulcro di **come inserire un pulsante activex** in un file Word usando Java.

## Come impostare le dimensioni del pulsante

Un pulsante troppo piccolo o disallineato appare poco professionale. Puoi regolare la larghezza, l'altezza e le coordinate tramite le proprietà del controllo.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Queste quattro righe rispondono a **come impostare le dimensioni del pulsante** in modo affidabile. I valori sono espressi in punti (1 pt = 1/72 pollice), che corrispondono al sistema di misurazione interno di Word.

## Imposta la didascalia del pulsante

Il testo che appare sul pulsante è controllato dalla proprietà `Caption`. Impostare un'etichetta chiara migliora l'usabilità.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Puoi sostituire `"Click Me"` con qualsiasi stringa adatta alla tua applicazione, come `"Submit"` o `"Generate Report"`.

## Salva e verifica il file Word

Infine, persisti il documento su disco. Il file conterrà la pagina vuota e il nuovo pulsante ActiveX inserito.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Dopo aver eseguito il programma, apri `output/CommandButton.docx` in Microsoft Word. Dovresti vedere una singola pagina con un pulsante posizionato alle coordinate specificate. Cliccare il pulsante in Word attiverà il comportamento predefinito di ActiveX (che è tipicamente un'operazione nulla a meno che non colleghi una macro).

### Output previsto

- Un file chiamato `CommandButton.docx` situato nella cartella `output`.
- Il documento contiene una pagina vuota.
- Un **CommandButton** ActiveX è visualizzato a (100 pt, 150 pt) con una dimensione di 120 pt × 30 pt e la didascalia “Click Me”.

## Esempio completo, eseguibile

Di seguito trovi il file sorgente completo che puoi copiare nel tuo IDE. Tutte le importazioni necessarie sono incluse e il codice segue la struttura passo‑passo descritta sopra.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Domande comuni e casi particolari

| Question | Answer |
|----------|--------|
| **Il pulsante funzionerà su tutte le versioni di Word?** | Il CommandButton è un controllo ActiveX legacy supportato dalle versioni desktop di Word su Windows. Non appare in Word per macOS o Word Online. |
| **Posso aggiungere una macro gestore di click programmaticamente?** | Aspose.Words non incorpora codice VBA. Devi aggiungere una macro manualmente o tramite il modello a oggetti di Word dopo che il documento è stato generato. |
| **E se ho bisogno di un tipo di controllo diverso?** | Sostituisci `Forms2OleControlType.COMMAND_BUTTON` con qualsiasi altro valore enum, come `CHECK_BOX` o `OPTION_BUTTON`. |
| **Come cambiare il font o il colore del pulsante?** | Usa i metodi `setFontName`, `setFontSize` e `setForeColor` sull'oggetto `Forms2OleControl`. |
| **Esiste un modo per inserire il pulsante in un documento esistente?** | Carica il file esistente con `new Document("Existing.docx")` e poi segui gli stessi passaggi di inserimento. |

## Prossimi passi

- Esplora le tecniche **create word document java** per aggiungere tabelle, immagini e testo formattato.
- Combina il pulsante con una macro VBA per eseguire azioni personalizzate quando l'utente lo clicca.
- Usa la funzionalità di mail‑merge di Aspose.Words per generare lettere personalizzate che includono controlli ActiveX.
- Per soluzioni cross‑platform, considera l'uso dei Content Controls (`StructuredDocumentTag`) al posto di ActiveX, che sono supportati in Word per il web.

---

Seguendo questo tutorial ora sai come **creare un documento Word vuoto**, **inserire un pulsante di comando ActiveX** e **impostare le dimensioni del pulsante** usando Java. L'approccio funziona con qualsiasi JDK recente e ti offre il pieno controllo programmatico sui file Word, consentendo la generazione automatizzata di documenti per report, moduli e modelli interattivi.

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare ulteriori funzionalità dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea un documento Word vuoto e aggiungi un pulsante ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Come inserire un pulsante di comando in un documento Word usando Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Come creare un documento Word vuoto con Aspose.Words per Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}