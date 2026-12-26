---
category: general
date: 2026-12-20
description: Crea una forma rettangolare in un documento Word usando Java, poi raggruppa
  le forme in Word, aggiungi una forma linea, imposta il colore di riempimento e imposta
  il colore della linea.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: it
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Crea una forma rettangolare e raggruppa le forme in Word con Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Crea forma rettangolare e raggruppa forme in Word con Java
url: /it/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crea forma rettangolare e raggruppa forme in Word con Java

Se hai bisogno di **create rectangle shape** in un documento Word usando Java, questa guida ti mostra esattamente come fare. Imparerai anche a **group shapes in Word**, **add line shape**, **set fill color** e **set line color** — tutto in un unico esempio eseguibile.

Lavorare con Word in modo programmatico spesso sembra un esercizio di giocoleria con molti piccoli oggetti. Questo tutorial elimina le ipotesi, guidandoti passo passo, dall’inizializzazione del documento al salvataggio del file finale. Alla fine avrai un file `.docx` che contiene un rettangolo e una linea, entrambi inseriti all’interno di un `GroupShape`.

## Prerequisiti

Prima di iniziare, assicurati di avere:

* Java 17 (o qualsiasi JDK recente) installato.  
* La libreria Aspose.Words per Java aggiunta al tuo progetto (coordinate Maven Central: `com.aspose:aspose-words:23.12`).  
* Una conoscenza di base della sintassi Java e della programmazione orientata agli oggetti.

Non sono necessari strumenti aggiuntivi; il codice funziona su qualsiasi piattaforma che supporti Java.

## Passo 1: Crea forma rettangolare con DocumentBuilder

Il primo compito è creare un documento vuoto e inserire un rettangolo. Il rettangolo diventerà in seguito parte di una forma raggruppata.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Perché questo passaggio è importante:* `DocumentBuilder` fornisce un'API di alto livello per inserire oggetti direttamente nel flusso del documento. Creando prima un `GroupShape`, garantisci che sia il rettangolo sia la linea condividano lo stesso spazio di coordinate, rendendo la successiva posizionamento prevedibile.

## Passo 2: Raggruppa forme in Word usando un GroupShape

Un `GroupShape` funziona come una tela che può contenere più forme figlie. Aggiungere il rettangolo al gruppo lo mantiene organizzato e consente trasformazioni collettive (ad esempio, spostare entrambe le forme insieme).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Consiglio:* Regola `setLeft` e `setTop` per posizionare il rettangolo esattamente dove ti serve all’interno del gruppo.

## Passo 3: Aggiungi forma linea al gruppo

Ora inseriamo una linea che condividerà lo stesso sistema di coordinate del rettangolo. Questo dimostra come **add line shape** a una collezione raggruppata.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Perché funziona:* L’aspetto visivo di una linea è definito dalla sua larghezza e dalle proprietà `LineFormat`, non dall’altezza. Impostando l’altezza a `0`, la linea rimane perfettamente orizzontale.

## Passo 4: Imposta il colore di riempimento per il rettangolo

Un rettangolo senza riempimento è invisibile su una pagina bianca. Usa **set fill color** per farlo risaltare.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Nota pratica:* `java.awt.Color` offre un’ampia gamma di colori predefiniti. Puoi anche creare colori personalizzati con `new Color(r, g, b)`.

## Passo 5: Imposta il colore della linea

Allo stesso modo, una linea necessita di un colore di tratto per essere visibile. Questo passaggio dimostra **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Consiglio:* `LineFormat` controlla non solo il colore, ma anche lo stile del tratto, lo spessore e le estremità. Sentiti libero di esplorare `setWeight`, `setDashStyle`, ecc., per ottenere visuali più ricche.

## Passo 6: Salva il documento con le forme raggruppate

Infine, scrivi il documento su disco. Il file risultante contiene il rettangolo e la linea, entrambi all’interno di un unico gruppo.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Risultato atteso:** Aprendo `GroupShapeDemo.docx` in Microsoft Word vedrai un rettangolo grigio chiaro e una linea orizzontale blu, entrambi selezionabili come un unico oggetto raggruppato. Puoi spostarli, ridimensionarli o ruotarli insieme, il che è ideale per creare diagrammi complessi in modo programmatico.

## Esempio completo, eseguibile

Di seguito trovi il programma completo senza parti omesse. Copialo in un file `InsertGroupShapeDemo.java`, aggiungi la dipendenza Aspose.Words e eseguilo.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Esegui il programma con:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Il file `GroupShapeDemo.docx` generato sarà collocato nella directory corrente.

## Domande comuni e casi particolari

| Domanda | Risposta |
|----------|----------|
| **Posso aggiungere più di due forme?** | Sì. Chiama `group.appendChild(yourShape)` per ogni forma aggiuntiva. |
| **E se ho bisogno di un gruppo ruotato?** | Dopo aver creato il gruppo, usa `group.setRotationAngle(angleInDegrees)` per ruotare l’intera collezione. |
| **Esiste un limite alle dimensioni del gruppo?** | Le dimensioni del gruppo sono definite dalle misure passate a `insertGroupShape(width, height)`. Aumenta questi valori se le tue forme si estendono oltre i limiti attuali. |
| **Come modifico il bordo del rettangolo?** | Usa `rectangle.getLineFormat().setColor(Color.BLACK)` e `rectangle.getLineFormat().setWeight(1.0)` per impostare colore e spessore del bordo. |
| **Quale versione di Aspose.Words è necessaria?** | Il codice funziona con Aspose.Words per Java 23.12 e successive; versioni precedenti potrebbero avere firme di metodo diverse. |

## Conclusione

Hai imparato come **create rectangle shape** in un documento Word con Java, **group shapes in Word**, **add line shape**, **set fill color** e **set line color**. Questo esempio end‑to‑end ti fornisce una solida base per creare documenti Word più ricchi in modo programmatico.

Successivamente, considera di approfondire:

* **Applicare testo alle forme** (`Shape.setText`).  
* **Usare `ShapeType.OVAL` o `ShapeType.PICTURE`** per una maggiore varietà visiva.  
* **Esportare il documento in PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Sentiti libero di sperimentare con colori, dimensioni e trasformazioni di gruppo diversi per adattarli alle tue esigenze di reporting o generazione di diagrammi. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial trattano argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo‑passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}