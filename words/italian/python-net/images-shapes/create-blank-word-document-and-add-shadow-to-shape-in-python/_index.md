---
category: general
date: 2026-12-01
description: Crea un documento Word vuoto in Python, poi impara come aggiungere un'ombra
  a una forma, applicare l'effetto ombra e modificare l'opacità dell'ombra per documenti
  rifiniti.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: it
lastmod: 2026-12-01
og_description: Crea un documento Word vuoto in Python, poi aggiungi un'ombra a una
  forma, applica l'effetto ombra e modifica l'opacità dell'ombra per documenti rifiniti.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Crea un documento Word vuoto e aggiungi l'ombra alla forma in Python
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Crea un documento Word vuoto e aggiungi l'ombra alla forma in Python
url: /it/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crea un documento Word vuoto e aggiungi un'ombra a una forma in Python

Se hai bisogno di **creare un documento Word vuoto** con Aspose.Words per Python, questa guida ti mostra i passaggi esatti. Scoprirai anche **come aggiungere un'ombra** a una forma, **applicare l'effetto ombra** e **modificare l'opacità dell'ombra** per un aspetto professionale.

Un documento vuoto è la tela per ogni attività di automazione Word. Alla fine di questo tutorial sarai in grado di generare un `.docx` vuoto, inserire una forma e personalizzare l'aspetto della sua ombra—tutto con poche righe di codice Python.

## Cosa ti servirà

* Python 3.8 o versioni successive.
* Il pacchetto `aspose-words` (`pip install aspose-words`).
* Familiarità di base con la programmazione Python.
* Un IDE o un editor di testo a tua scelta.

Questi prerequisiti garantiscono che il codice venga eseguito senza configurazioni aggiuntive.

## Crea un documento Word vuoto – configurazione iniziale

Il primo passo è istanziare un oggetto `Document` vuoto. Questo oggetto rappresenta un file Word completamente vuoto che potrai successivamente popolare con contenuti.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` crea una rappresentazione in‑memoria di un file `.docx` senza paragrafi, tabelle o forme. Partire da una tela pulita garantisce che qualsiasi formattazione aggiunta sia completamente sotto il tuo controllo.

## Aggiungi una forma al documento

Un'ombra può essere applicata solo a un oggetto di disegno. Qui inseriamo una semplice forma rettangolare nella prima pagina.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` fornisce un'API comoda per inserire oggetti. La forma diventa il primo figlio dell'albero dei nodi del documento, il che è necessario per il passo successivo che recupera la forma.

## Come aggiungere un'ombra a una forma

Ora individuiamo la forma appena aggiunta e abilitiamo la sua ombra. L'oggetto `ShadowFormat` controlla ogni aspetto visivo dell'ombra.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Impostare `visible` su `True` attiva l'ombra. Se il documento non contiene forme, `get_child` genererebbe un errore; pertanto, assicurati che una forma esista prima di chiamare questo metodo (come abbiamo fatto nel passo precedente).

## Applica le impostazioni dell'effetto ombra

L'aspetto di un'ombra è definito da offset, raggio di sfocatura e colore. Regolare questi valori ti permette di imitare l'illuminazione del mondo reale.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` e `offset_y` spostano l'ombra rispetto alla forma.
* `blur` determina quanto sfocata appare il bordo dell'ombra.
* `color` ti consente di scegliere qualsiasi valore RGB; il nero è un valore predefinito comune.

Questi parametri insieme costituiscono la logica di **applicazione dell'effetto ombra** di cui hai bisogno per la maggior parte dei documenti.

## Modifica l'opacità dell'ombra per un aspetto perfezionato

L'opacità controlla quanto trasparente appare l'ombra. Un valore di `0` è completamente trasparente, mentre `1` è completamente opaco.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Regolando `opacity`, puoi creare sottili indizi di profondità o ombre audaci e drammatiche. Questo completa la parte di **modifica dell'opacità dell'ombra** del tutorial.

## Salva il documento

Dopo aver configurato l'ombra, scrivi il documento su disco. Puoi aprire il file risultante in Microsoft Word per verificare l'effetto.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Quando apri *ShadowShape.docx*, vedrai una pagina vuota contenente un rettangolo con un'ombra morbida, semi‑trasparente, spostata di 5 pt in entrambe le direzioni.

![Risultato della creazione di un documento Word vuoto con una forma con effetto ombra](https://example.com/placeholder-image.png){: .center-image alt="Risultato della creazione di un documento Word vuoto con una forma con effetto ombra"}

*L'immagine sopra mostra il risultato finale: una forma rettangolare con un'ombra visibile applicata.*

## Esempio completo eseguibile

Unire tutti i passaggi ti fornisce uno script autonomo che puoi eseguire immediatamente.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Output previsto:** Un file chiamato *ShadowShape.docx* contenente una singola pagina con un rettangolo che proietta un'ombra al 50 % opaca, sfocata, spostata di 5 pt.

## Problemi comuni e consigli di best‑practice

* **Shape existence:** Aggiungi sempre una forma prima di provare ad accedere al suo `shadow_format`. Tentare di recuperare una forma inesistente genera un `ValueError`.
* **Units:** Gli offset e la sfocatura sono misurati in punti (1 pt = 1/72 in). Regola questi numeri in base al layout finale del documento.
* **Performance:** Abilitare le ombre su molte forme può aumentare la dimensione del file. Usale con parsimonia per titoli o grafiche di richiamo.
* **Color consistency:** Se il tuo documento utilizza una palette di colori aziendali, imposta `shadow.color` per corrispondere alla palette per un aspetto coerente.

## Conclusione

Ora sai come **creare un documento Word vuoto** in Python, **aggiungere un'ombra a una forma**, **applicare l'effetto ombra** e **modificare l'opacità dell'ombra** per ottenere uno stile visivo raffinato. L'esempio completo dimostra un flusso di lavoro minimale ma funzionale che può essere ampliato per scenari più complessi come più forme, ombre sfumate o opacità dinamica basata sull'input dell'utente.

### Cosa c'è dopo?

* Esplora **add shadow to shape** con diversi valori `ShapeType` (ad esempio, `ELLIPSE`, `CLOUD`).
* Combina le ombre con altre opzioni di formattazione come smussi o riflessi.
* Automatizza l'elaborazione di massa di documenti esistenti per aggiungere uno stile di ombra coerente in tutta la suite di report.

Sentiti libero di sperimentare con i parametri e integrare questa tecnica nei tuoi pipeline di generazione di documenti. Buon coding!

## Cosa dovresti imparare dopo?

I seguenti tutorial coprono argomenti strettamente correlati che si basano sulle tecniche dimostrate in questa guida. Ogni risorsa include esempi di codice completi e funzionanti con spiegazioni passo passo per aiutarti a padroneggiare funzionalità aggiuntive dell'API ed esplorare approcci di implementazione alternativi nei tuoi progetti.

- [Crea un documento Word vuoto e aggiungi un'ombra a una forma – Guida completa Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Come aggiungere un'ombra a una forma Word usando Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Aggiungi ombra a una forma in Word con Python – Guida completa](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}