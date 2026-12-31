---
category: general
date: 2026-12-31
description: Scopri come creare un documento Word vuoto, raggruppare le forme e nasconderle
  usando Java. Questa guida copre il raggruppamento e la nasconditura delle forme
  in Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: it
lastmod: 2026-12-31
og_description: Crea un documento Word vuoto, raggruppa le forme e nascondile con
  Java. Segui questo tutorial completo per padroneggiare la gestione delle forme in
  Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Crea un documento Word vuoto e gestisci le forme in Java – guida passo‑passo
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Come creare un documento Word vuoto e manipolare le forme con Java
url: /it/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Come creare un documento Word vuoto e manipolare le forme con Java

Se hai bisogno di **creare un documento Word vuoto** che in seguito contenga grafiche personalizzate, questo tutorial ti mostra esattamente come fare. Vedrai come raggruppare diversi oggetti di disegno, nascondere l'intero gruppo e infine salvare il risultato come file `.docx` — tutto con Java e Aspose.Words.

Oltre all'obiettivo principale, tratteremo **come raggruppare le forme** e **come nascondere le forme** in modo che non compaiano all'apertura del documento. Alla fine di questa guida avrai uno snippet di codice riutilizzabile da inserire in qualsiasi progetto Java.

## Prerequisiti

Prima di iniziare, assicurati di avere:

| Requisito | Motivo |
|-------------|--------|
| Java 17 o successivo | Le ultime funzionalità del linguaggio e migliori prestazioni |
| Aspose.Words per Java 24.10 (o più recente) | Fornisce le API `Document`, `DocumentBuilder`, `GroupShape` e `Shape` utilizzate nell'esempio |
| Strumento di build Maven o Gradle | Semplifica l'aggiunta della dipendenza Aspose.Words |
| Un IDE come IntelliJ IDEA o Eclipse | Per una compilazione e debug facili |

Aggiungi la dipendenza Aspose.Words al tuo `pom.xml` se usi Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Oppure a `build.gradle` per Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Passo 1: Creare un documento Word vuoto

Il primo passo è istanziare un oggetto `Document` vuoto. Questo oggetto rappresenta l'intero file Word e inizia senza contenuto.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Perché è importante*: Un documento vuoto ti offre una tela pulita. Il `DocumentBuilder` semplifica l'inserimento di forme, paragrafi e altri nodi senza dover navigare manualmente l'albero del documento.

## Passo 2: Inserire una forma di gruppo per contenere altri oggetti di disegno

Una **group shape** funziona come un contenitore; qualsiasi forma vi aggiungi si muove e si formatta insieme. Questo è il fulcro di **come raggruppare le forme** in Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Perché è importante*: Raggruppare le forme è utile quando devi trattare più grafiche come un'unica unità — ad esempio, spostare insieme un logo e la sua didascalia.

## Passo 3: Aggiungere una forma rettangolare all'interno del gruppo

Ora creiamo un rettangolo, impostiamo le sue dimensioni e lo colleghiamo al gruppo creato in precedenza.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Perché è importante*: Aggiungendo il rettangolo al `GroupShape`, esso eredita la visibilità e la posizione del gruppo. Puoi aggiungere quante forme desideri — linee, immagini, caselle di testo — usando lo stesso metodo `appendChild`.

## Passo 4: Nascondere l'intero gruppo in modo che non sia visibile all'apertura del documento

A volte è necessario memorizzare metadati o grafiche segnaposto che devono rimanere invisibili fino a un passaggio successivo. Questa è l'essenza di **come nascondere le forme**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Perché è importante*: Impostare `Hidden` su `true` segna il gruppo come invisibile nell'interfaccia di Word. I dati della forma rimangono nel file, consentendo di renderli visibili programmaticamente in seguito, se necessario.

## Passo 5: Salvare il documento su disco

Infine, persisti il documento in una posizione a tua scelta. Il file conterrà la forma di gruppo nascosta.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Perché è importante*: Il salvataggio finalizza tutte le modifiche. La cartella `output` dovrebbe esistere oppure puoi crearla programmaticamente con `new File("output").mkdirs();`.

## Esempio completo e eseguibile

Mettendo tutto insieme, ecco un programma Java autonomo che puoi compilare ed eseguire direttamente.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Output previsto**

Quando apri `GroupShapeExample.docx` in Microsoft Word, il documento appare completamente vuoto perché la forma di gruppo è nascosta. Se ispezioni il file con il “Pannello di selezione” di Word (`Home → Editing → Select → Selection Pane…`), vedrai un gruppo nascosto chiamato “GroupShape”. Deselezionando l'icona a forma di occhio verrà mostrato il rettangolo.

## Domande comuni e gestione dei casi limite

| Domanda | Risposta |
|----------|--------|
| *Posso rendere visibile il gruppo in seguito?* | Sì. Recupera il gruppo tramite `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` e chiama `setHidden(false)`. |
| *Cosa succede se ho bisogno di più forme nello stesso gruppo?* | Chiama `group.appendChild(otherShape)` per ogni forma aggiuntiva. Tutti i figli condividono la visibilità e la trasformazione del gruppo. |
| *Il flag nascosto influisce sulla stampa?* | Le forme nascoste **non** vengono stampate per impostazione predefinita, in linea con il comportamento di Word. |
| *C'è un impatto sulle prestazioni quando esistono molti gruppi nascosti?* | Minimo. I nodi nascosti fanno ancora parte dell'albero del documento, ma non aumentano in modo significativo il tempo di rendering. |
| *Posso impostare altre proprietà (ad esempio rotazione) sul gruppo?* | Assolutamente. Usa `group.setRotation(double angle)` o `group.setLeft(double x)`, `group.setTop(double y)` per riposizionare o ruotare l'intero gruppo. |

## Consigli professionali

- **Usa nomi descrittivi**: Assegna un nome significativo al gruppo (`group.setName("LogoGroup")`) per facilitare il recupero successivo.  
- **Nascondi/rendi visibile in batch**: Se devi alternare la visibilità di più gruppi, iterali e imposta `Hidden` in un'unica operazione per ridurre le chiamate API.  
- **Combina con i segnalibri**: Accoppia i gruppi nascosti con i segnalibri per creare modelli interattivi che possono essere rivelati programmaticamente in base all'input dell'utente.  

## Prossimi passi

Ora che hai padroneggiato **creare un documento Word vuoto**, **come raggruppare le forme** e **come nascondere le forme**, potresti esplorare:

- Aggiungere immagini a una group shape (`ShapeType.IMAGE`).  
- Applicare bordi e colori di riempimento alle forme per visuali più ricche.  
- Usare il **Pannello di selezione** programmaticamente per elencare tutti gli oggetti nascosti.  
- Convertire il `.docx` risultante in PDF mantenendo gli elementi nascosti (usa `doc.save("output.pdf")`).  

Queste estensioni ti permettono di creare modelli di documento sofisticati, generatori di report automatizzati e componenti UI dinamici basati su Word.

---

*Hai imparato come creare un documento Word vuoto, raggruppare oggetti di disegno, nasconderli e salvare il file usando Java. Sentiti libero di adattare il codice alle tue scenari di automazione e condividi i tuoi risultati nei commenti!*

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità API aggiuntive ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Come creare un documento Word vuoto e raggruppare le forme in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Come creare e inserire forme ellisse e rettangolo all'interno di una group shape in un documento Word usando Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Creare un documento Word programmaticamente, aggiungere e nascondere una forma in Java usando Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)