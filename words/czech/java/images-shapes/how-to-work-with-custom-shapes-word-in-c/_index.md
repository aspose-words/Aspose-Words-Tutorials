---
category: general
date: 2026-12-01
description: Naučte se, jak v C# použít vlastní tvary ve Wordu k vložení obdélníkového
  tvaru, seskupení více tvarů a skrytí tvaru ve Word dokumentu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: cs
lastmod: 2026-12-01
og_description: Vlastní tvary ve Wordu v C# vám umožňují vložit obdélníkový tvar,
  seskupit více tvarů a skrýt tvar ve Wordu pomocí několika řádků kódu.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Vlastní tvary ve Wordu v C# – vkládat, seskupovat a skrývat tvary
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
title: Jak pracovat s vlastními tvary ve Wordu v C#
url: /cs/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak pracovat s vlastními tvary Word v C#

Pokud potřebujete pracovat s vlastními tvary Word v souboru .docx, tento průvodce vám ukáže kompletní postup. Naučíte se, jak vložit obdélníkový tvar, seskupit více tvarů a skrýt tvar ve Wordu pomocí Aspose.Words pro .NET.

Vytváření a správa tvarů v dokumentech Word často působí jako samostatná úloha UI, ale programové řízení vám poskytuje opakovatelné, automatizované výsledky. Tento tutoriál pokrývá vše, co potřebujete, od nastavení projektu až po plně spustitelný příklad.

## Požadavky

* .NET 6.0 SDK nebo novější nainstalovaný  
* Visual Studio 2022 (nebo jakékoli IDE podporující .NET)  
* Licence Aspose.Words pro .NET (bezplatná zkušební verze funguje pro testování)  

Také potřebujete odkaz na NuGet balíček `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Vytvoření vlastních tvarů ve Wordu pomocí C#

Prvním krokem je vytvořit nový objekt `Document` a `DocumentBuilder`. Builder vám poskytuje metody pro umístění tvarů kdekoli v dokumentu.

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

Třída `Document` představuje celý soubor .docx, zatímco `DocumentBuilder` funguje jako kurzor, který vám umožňuje přidávat odstavce, tabulky a tvary.

## Vložení obdélníkového tvaru

Pro demonstraci **vložení obdélníkového tvaru** zavolejte `InsertShape` s `ShapeType.Rectangle`. Metoda přijímá typ tvaru a jeho šířku/výšku v bodech (1 pt = 1/72 palce).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Obdélník nyní existuje na aktuální stránce. V případě potřeby jej můžete později přesunout úpravou jeho vlastností `Left` a `Top`.

## Vložení eliptického tvaru (volitelné)

Běžným doplňkem k obdélníku je elipsa. Přidání elipsy následuje stejný vzor.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Oba tvary jsou nezávislé objekty, které můžete manipulovat jednotlivě.

## Seskupení více tvarů

Když chcete zacházet s několika tvary jako s jednou jednotkou, **jak seskupit tvary** vytvořením `GroupShape`. Skupina funguje jako kontejner; jakákoli transformace aplikovaná na skupinu ovlivní všechny podřízené tvary.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

V tomto okamžiku jsou obdélník a elipsa **seskupeny do jedné skupiny**. Můžete otáčet, měnit velikost nebo přesouvat skupinu jako celek.

## Skrytí tvaru ve Wordu

Někdy potřebujete, aby tvar existoval ve struktuře dokumentu, ale zůstal neviditelný pro čtenáře. Vlastnost `Hidden` implementuje **skrytí tvaru ve Wordu**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Když je `Hidden` nastaveno na `true`, tvar se v renderovaném dokumentu neobjeví, ale zůstane v XML. To je užitečné pro ukládání metadat nebo zástupných znaků, které později odhalíte programově.

## Uložení dokumentu obsahujícího seskupené tvary

Nakonec zapište dokument na disk. Soubor bude obsahovat skrytou skupinu, kterou můžete ověřit otevřením dokumentu v Microsoft Word a zapnutím možnosti „Zobrazit skrytý text“ (Soubor → Možnosti → Zobrazení).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Spuštěním programu se vytvoří `GroupedShapes.docx` ve výstupní složce. Otevřením souboru nevidíte žádné viditelné tvary, protože skupina je skrytá, ale XML stále odkazuje na obdélník a elipsu.

![Příklad vlastních tvarů ve Wordu](https://example.com/images/custom-shapes-word.png "Příklad vlastních tvarů ve Wordu")

*Snímek obrazovky ilustruje skrytou skupinu (viditelnou pouze při povoleném skrytém textu).*

## Běžné varianty a okrajové případy

### Přidání více než dvou tvarů

Můžete připojit libovolný počet tvarů k `GroupShape`. Stačí zavolat `groupShape.AppendChild` pro každý nový tvar. Mějte na paměti, že každý podřízený tvar musí být vytvořen se stejnou instancí `DocumentBuilder`; jinak obdržíte `ArgumentException`.

### Změna viditelnosti po uložení

Pokud potřebujete později odhalit skrytý tvar, načtěte dokument, najděte skupinu a nastavte `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Umístění tvarů relativně k textu

Ve výchozím nastavení jsou vložené tvary ukotveny k odstavci, kde je umístěn builder. Pro ukotvení k určité stránce nebo okraji upravte vlastnosti `RelativeHorizontalPosition` a `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Kompatibilita se staršími verzemi Wordu

Aspose.Words zapisuje moderní formát Open XML, který dokáže číst Word 2007 a novější. Pokud potřebujete podporovat Word 2003, uložte dokument jako `.doc` místo `.docx`. API tvarů zůstává stejné.

## Praktické tipy

* **Tip:** Nastavte `Shape.WrapType = WrapType.None`, když chcete, aby se tvar vznášel nad textem bez ovlivnění rozvržení.  
* **Dejte pozor na:** Přidání tvaru do skupiny, která již obsahuje stejnou instanci tvaru, vyvolá `InvalidOperationException`. Vždy vytvořte nový tvar před přidáním.  
* **Poznámka k výkonu:** Seskupení mnoha tvarů může zvýšit velikost souboru, protože geometrie každého tvaru je uložena samostatně. Pokud potřebujete jen vizuální kompozici, zvažte nakreslení jediného tvaru s komplexní cestou místo skupiny.

## Kompletní výpis zdrojového kódu

Níže je kompletní, připravený ke spuštění program. Zkopírujte jej do nového konzolového projektu, obnovte NuGet balíček a spusťte.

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

Spuštěním programu se vytvoří `GroupedShapes.docx`. Otevřením souboru ve Wordu nevidíte žádné viditelné tvary, pokud není zobrazen skrytý text, což potvrzuje, že **skrytí tvaru ve Wordu** fungovalo podle očekávání.

## Závěr

Nyní víte, jak použít **vlastní tvary Word** v C# k vložení obdélníkového tvaru, **seskupení více tvarů** a **skrytí tvaru ve Wordu** podle potřeby. Kompletní příklad demonstruje praktický workflow, který můžete přizpůsobit složitějším scénářům generování dokumentů, jako jsou dynamické diagramy, zástupné znaky pro pozdější data nebo interaktivní šablony.

**Další kroky**

* Prozkoumejte další typy tvarů, jako jsou `ShapeType.Polygon` nebo `ShapeType.Line`.  
* Kombinujte seskupené tvary s ovládacími prvky obsahu pro vytvoření znovupoužitelných šablon.  
* Naučte se, jak exportovat dokument do PDF při zachování vlastností tvarů.

Neváhejte experimentovat s kódem, upravovat rozměry nebo přidávat text uvnitř tvarů. Ovládnutí vlastních tvarů Word otevírá dveře k pokročilé automatizaci Wordu, která přesahuje pouhý text. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vložit tvar a seskupit více tvarů pomocí Aspose.Words DocumentBuilder v C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Vytvořit obdélníkový tvar a seskupit více tvarů v C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Jak seskupit tvary ve Wordu pomocí C# a Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}