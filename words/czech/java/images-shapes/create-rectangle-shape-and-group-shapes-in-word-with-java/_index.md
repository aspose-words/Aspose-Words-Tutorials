---
category: general
date: 2026-12-20
description: Vytvořte obdélníkový tvar ve Word dokumentu pomocí Javy, poté ve Wordu
  seskupte tvary, přidejte tvar čáry, nastavte barvu výplně a barvu čáry.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: cs
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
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
title: Create rectangle shape and group shapes in Word with Java
url: /cs/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření obdélníkového tvaru a seskupení tvarů ve Wordu pomocí Javy

Pokud potřebujete **create rectangle shape** v dokumentu Word pomocí Javy, tento návod vám přesně ukáže, jak na to. Také se naučíte **group shapes in Word**, **add line shape**, **set fill color** a **set line color** — vše v jednom spustitelném příkladu.

Práce s Wordem programově se často připomíná žonglování s mnoha malými objekty. Tento tutoriál odstraňuje hádání tím, že vás provede každým krokem, od inicializace dokumentu až po uložení finálního souboru. Na konci budete mít soubor `.docx`, který obsahuje obdélník a čáru, oba zabalené uvnitř `GroupShape`.

## Požadavky

* Java 17 (nebo jakýkoli recentní JDK) nainstalovaný.
* Knihovna Aspose.Words for Java přidaná do vašeho projektu (Maven Central coordinates: `com.aspose:aspose-words:23.12`).
* Základní znalost syntaxe Javy a objektově orientovaného programování.

Žádné další nástroje nejsou potřeba; kód běží na jakékoli platformě, která podporuje Javu.

## Krok 1: Vytvoření obdélníkového tvaru pomocí DocumentBuilder

Prvním úkolem je vytvořit prázdný dokument a vložit obdélník. Obdélník se později stane součástí seskupeného tvaru.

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

*Proč je tento krok důležitý:* `DocumentBuilder` poskytuje vysokou úroveň API pro vkládání objektů přímo do toku dokumentu. Vytvořením `GroupShape` jako první zajistíte, že jak obdélník, tak čára sdílejí stejný souřadnicový prostor, což umožňuje předvídatelné pozicování později.

## Krok 2: Seskupení tvarů ve Wordu pomocí GroupShape

`GroupShape` funguje jako plátno, které může obsahovat více podřízených tvarů. Přidání obdélníku do skupiny ho udržuje uspořádaný a umožňuje kolektivní transformace (např. přesun obou tvarů najednou).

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

*Tip:* Upravte `setLeft` a `setTop` pro přesné umístění obdélníku tam, kde jej potřebujete uvnitř skupiny.

## Krok 3: Přidání čárového tvaru do skupiny

Nyní vložíme čáru, která bude sdílet stejný souřadnicový systém jako obdélník. Toto ukazuje, jak **add line shape** do seskupené kolekce.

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

*Proč to funguje:* Vzhled čáry je definován její šířkou a vlastnostmi `LineFormat`, nikoli výškou. Nastavením výšky na `0` zůstane čára dokonale horizontální.

## Krok 4: Nastavení barvy výplně pro obdélník

Obdélník bez výplně je na bílé stránce neviditelný. Použijte **set fill color**, aby vynikl.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Praktická poznámka:* `java.awt.Color` poskytuje širokou škálu předdefinovaných barev. Můžete také vytvořit vlastní barvy pomocí `new Color(r, g, b)`.

## Krok 5: Nastavení barvy čáry pro čáru

Podobně, čára potřebuje barvu tahu, aby byla viditelná. Tento krok ukazuje **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Tip:* `LineFormat` řídí nejen barvu, ale také styl čárkování, tloušťku a koncové čepice. Klidně prozkoumejte `setWeight`, `setDashStyle` a podobně pro bohatší vizuály.

## Krok 6: Uložení dokumentu se seskupenými tvary

Nakonec zapíšete dokument na disk. Výsledný soubor obsahuje obdélník a čáru, oba uvnitř jedné skupiny.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Očekávaný výsledek:** Otevřením `GroupShapeDemo.docx` v Microsoft Word se zobrazí světle šedý obdélník a modrá horizontální čára, oba vybratelné jako jeden seskupený objekt. Můžete je společně přesouvat, měnit jejich velikost nebo otáčet, což je ideální pro programové vytváření složitých diagramů.

## Kompletní, spustitelný příklad

Níže je kompletní program bez jakýchkoli vynechaných částí. Zkopírujte jej do souboru `InsertGroupShapeDemo.java`, přidejte závislost Aspose.Words a spusťte jej.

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

Spusťte program pomocí:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Vygenerovaný `GroupShapeDemo.docx` bude umístěn v aktuálním adresáři.

## Časté otázky a okrajové případy

| Question | Answer |
|----------|--------|
| **Mohu přidat více než dva tvary?** | Ano. Zavolejte `group.appendChild(yourShape)` pro každý další tvar. |
| **Co když potřebuji otočenou skupinu?** | Po vytvoření skupiny použijte `group.setRotationAngle(angleInDegrees)` pro otočení celé kolekce. |
| **Existuje limit velikosti skupiny?** | Velikost skupiny je definována rozměry, které předáte do `insertGroupShape(width, height)`. Zvyšte tyto hodnoty, pokud vaše tvary přesahují aktuální hranice. |
| **Jak změním okraj obdélníku?** | Použijte `rectangle.getLineFormat().setColor(Color.BLACK)` a `rectangle.getLineFormat().setWeight(1.0)` pro nastavení barvy a tloušťky okraje. |
| **Jaká verze Aspose.Words je vyžadována?** | Kód funguje s Aspose.Words for Java 23.12 a novější; starší verze mohou mít odlišné signatury metod. |

## Závěr

Naučili jste se, jak **create rectangle shape** v dokumentu Word pomocí Javy, **group shapes in Word**, **add line shape**, **set fill color** a **set line color**. Tento kompletní příklad vám poskytuje pevný základ pro programové vytváření bohatších dokumentů Word.

Dále zvažte prozkoumání:

* **Použití textu ve tvarech** (`Shape.setText`).
* **Použití `ShapeType.OVAL` nebo `ShapeType.PICTURE`** pro větší vizuální rozmanitost.
* **Export dokumentu do PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Neváhejte experimentovat s různými barvami, velikostmi a transformacemi skupiny, aby vyhovovaly vašim potřebám v reportingu nebo generování diagramů. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto návodu. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Přidání obdélníkového tvaru a seskupení tvarů v Javě](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Jak vytvořit a vložit elipsové a obdélníkové tvary uvnitř skupinového tvaru v dokumentu Word pomocí Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Vytvoření Word dokumentu v Javě – skrytí tvaru a nastavení barvy výplně](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}