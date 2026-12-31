---
category: general
date: 2026-12-31
description: Naučte se, jak vytvořit prázdný dokument Word, seskupit tvary a skrýt
  je pomocí Javy. Tento průvodce se zabývá seskupováním tvarů a jejich skrýváním v
  Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: cs
lastmod: 2026-12-31
og_description: Vytvořte prázdný dokument Word, seskupte tvary a skryjte je pomocí
  Javy. Sledujte tento kompletní tutoriál a ovládněte práci s tvary v Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Vytvořte prázdný dokument Word a spravujte tvary v Javě – průvodce krok
  za krokem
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
title: Jak vytvořit prázdný dokument Word a manipulovat s tvary v Javě
url: /cs/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Jak vytvořit prázdný dokument Word a manipulovat s tvary pomocí Javy

Pokud potřebujete **vytvořit prázdný dokument Word**, do kterého později přidáte vlastní grafiku, tento tutoriál vám ukáže přesně jak. Uvidíte, jak seskupit několik kreslicích objektů, skrýt celou skupinu a nakonec uložit výsledek jako soubor `.docx` – vše pomocí Javy a Aspose.Words.

Kromě hlavního cíle se podíváme na **jak seskupovat tvary** a **jak skrývat tvary**, aby se neobjevily při otevření dokumentu. Na konci tohoto průvodce budete mít znovupoužitelný úryvek kódu, který můžete vložit do libovolného Java projektu.

## Požadavky

Než začnete, ujistěte se, že máte:

| Požadavek | Důvod |
|-------------|--------|
| Java 17 nebo novější | Nejnovější jazykové funkce a lepší výkon |
| Aspose.Words pro Javu 24.10 (nebo novější) | Poskytuje API `Document`, `DocumentBuilder`, `GroupShape` a `Shape` používané v příkladu |
| Maven nebo Gradle | Zjednodušuje přidání závislosti Aspose.Words |
| IDE jako IntelliJ IDEA nebo Eclipse | Pro snadnou kompilaci a ladění |

Přidejte závislost Aspose.Words do svého `pom.xml`, pokud používáte Maven:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Nebo do `build.gradle` pro Gradle:

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Krok 1: Vytvořit prázdný dokument Word

Prvním krokem je vytvořit prázdný objekt `Document`. Tento objekt představuje celý soubor Word a začíná bez jakéhokoli obsahu.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Proč je to důležité*: Prázdný dokument vám poskytuje čisté plátno. `DocumentBuilder` usnadňuje vkládání tvarů, odstavců a dalších uzlů, aniž byste museli ručně procházet strom dokumentu.

## Krok 2: Vložit skupinový tvar, který bude obsahovat další kreslicí objekty

**Skupinový tvar** funguje jako kontejner; jakýkoli tvar, který do něj přidáte, se bude pohybovat a formátovat společně. Toto je jádro **jak seskupovat tvary** v Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Proč je to důležité*: Seskupování tvarů je užitečné, když potřebujete zacházet s několika grafikami jako s jednou jednotkou – např. přesunout logo a jeho popisek najednou.

## Krok 3: Přidat obdélníkový tvar do skupiny

Nyní vytvoříme obdélník, nastavíme jeho rozměry a připojíme ho k dříve vytvořené skupině.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Proč je to důležité*: Připojením obdélníku k `GroupShape` zdědí viditelnost a umístění skupiny. Můžete přidat libovolný počet tvarů – čáry, obrázky, textová pole – pomocí stejné metody `appendChild`.

## Krok 4: Skrýt celou skupinu, aby nebyla viditelná při otevření dokumentu

Někdy potřebujete uložit metadata nebo zástupné grafiky, které mají zůstat neviditelné až do pozdějšího kroku. To je podstata **jak skrývat tvary**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Proč je to důležité*: Nastavením `Hidden` na `true` označíte skupinu jako neviditelnou v uživatelském rozhraní Wordu. Data tvaru zůstávají v souboru, takže je můžete později programově odhalit, pokud bude potřeba.

## Krok 5: Uložit dokument na disk

Nakonec uložíme dokument na vámi zvolené místo. Soubor bude obsahovat skrytý skupinový tvar.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Proč je to důležité*: Uložení finalizuje všechny změny. Složka `output` by měla existovat, nebo ji můžete vytvořit programově pomocí `new File("output").mkdirs();`.

## Kompletní, spustitelný příklad

Když spojíme vše dohromady, získáme samostatný Java program, který můžete přímo zkompilovat a spustit.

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

**Očekávaný výstup**

Když otevřete `GroupShapeExample.docx` v Microsoft Wordu, dokument bude zcela prázdný, protože skupinový tvar je skrytý. Pokud soubor prozkoumáte pomocí panelu „Selection Pane“ ve Wordu (`Home → Editing → Select → Selection Pane…`), uvidíte skrytou skupinu pojmenovanou „GroupShape“. Zrušením zaškrtnutí ikony oka se obdélník zobrazí.

## Často kladené otázky a řešení okrajových případů

| Otázka | Odpověď |
|----------|--------|
| *Mohu skupinu později odkrýt?* | Ano. Získejte skupinu pomocí `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` a zavolejte `setHidden(false)`. |
| *Co když potřebuji ve stejné skupině více tvarů?* | Zavolejte `group.appendChild(otherShape)` pro každý další tvar. Všichni potomci sdílejí viditelnost a transformaci skupiny. |
| *Ovlivňuje skrytý příznak tisk?* | Skryté tvary **nejsou** tisknuty ve výchozím nastavení, což odpovídá chování Wordu. |
| *Má existování mnoha skrytých skupin dopad na výkon?* | Minimální. Skryté uzly jsou stále součástí stromu dokumentu, ale podstatně nezvyšují dobu vykreslování. |
| *Mohu nastavit další vlastnosti (např. rotaci) na skupinu?* | Rozhodně. Použijte `group.setRotation(double angle)` nebo `group.setLeft(double x)`, `group.setTop(double y)` pro přesunutí nebo otočení celé skupiny. |

## Profesionální tipy

- **Používejte popisná jména**: Přiřaďte skupině smysluplný název (`group.setName("LogoGroup")`), aby bylo později snazší ji vyhledat.
- **Hromadně skrývejte/odkrývejte**: Pokud potřebujete přepínat viditelnost několika skupin, projděte je v cyklu a nastavte `Hidden` najednou, čímž snížíte počet volání API.
- **Kombinujte se záložkami**: Spojte skryté skupiny se záložkami a vytvořte interaktivní šablony, které lze programově odhalit na základě vstupu uživatele.

## Další kroky

Nyní, když ovládáte **vytvoření prázdného dokumentu Word**, **seskupování tvarů** a **skrývání tvarů**, můžete zkusit:

- Přidání obrázků do skupinového tvaru (`ShapeType.IMAGE`).
- Použití okrajů a výplní na tvary pro bohatší vizuální vzhled.
- Programové využití **Selection Pane** k výpisu všech skrytých objektů.
- Převod výsledného `.docx` do PDF při zachování skrytých prvků (použijte `doc.save("output.pdf")`).

Tyto rozšíření vám umožní vytvářet sofistikované šablony dokumentů, automatizované generátory reportů a dynamické komponenty založené na Wordu.

---

*Naučili jste se, jak vytvořit prázdný dokument Word, seskupit kreslicí objekty, skrýt je a uložit soubor pomocí Javy. Klidně upravte kód pro své vlastní automatizační scénáře a podělte se o výsledky v komentářích!*

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy ve vlastních projektech.

- [How to create a blank Word document and group shapes in Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create a Word document programmatically, add and hide a shape in Java using Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)