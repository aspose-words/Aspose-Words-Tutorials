---
category: general
date: 2026-12-01
description: Naučte se, jak seskupovat tvary ve Wordu pomocí Aspose.Words C#. Tento
  podrobný návod pokrývá vytvoření tvarů, jejich seskupování a uložení dokumentu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: cs
lastmod: 2026-12-01
og_description: Jak seskupit tvary ve Wordu pomocí Aspose.Words C#. Postupujte podle
  tohoto tutoriálu a vytvořte obdélníky, kruhy a seskupte je programově.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Jak seskupit tvary ve Wordu pomocí Aspose.Words – kompletní průvodce C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Jak seskupit tvary ve Wordu pomocí Aspose.Words v C#
url: /cs/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak seskupit tvary ve Wordu pomocí Aspose.Words C#

Pokud potřebujete **seskupit tvary ve Wordu** pro zprávu, leták nebo automatizovaný dokument, tento průvodce vám poskytne připravené řešení připravené k okamžitému spuštění. Pomocí Aspose.Words C# API můžete vytvořit libovolnou kombinaci obdélníků, elips nebo vlastních kreslení a poté je sloučit do jediné skupinové podoby, která se chová jako jednotka.

Seskupování tvarů zjednodušuje umisťování, změnu velikosti a aplikaci kolektivního formátování — přesně to, co očekáváte při ručním výběru více objektů v uživatelském rozhraní Wordu. V následujících sekcích projdeme každý krok, vysvětlíme, proč je každé volání důležité, a ukážeme kompletní spustitelný kód.

Uvidíte také, jak funkce **Aspose.Words shape grouping** integruje s **C# Word shape API**, jak použít **InsertGroupShape method** a co zvážit u okrajových případů, jako jsou vnořené skupiny nebo různé formáty dokumentů.

## Požadavky

* .NET 6.0 (nebo novější) nainstalováno — Aspose.Words podporuje .NET Standard 2.0+.
* Platná licence Aspose.Words (nebo bezplatný evaluační klíč) pro odstranění vodoznaků.
* Visual Studio 2022 (nebo jakékoli C# IDE) pro sestavení a spuštění ukázky.
* Základní znalost syntaxe C# a objektového modelu Wordu.

Žádné další NuGet balíčky nejsou potřeba kromě `Aspose.Words`.

## Krok 1: Nastavení projektu a import jmenných prostorů

Vytvořte nový konzolový projekt a přidejte balíček Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Poté otevřete `Program.cs` a přidejte požadované `using` direktivy:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Tyto jmenné prostory vystavují **C# Word shape API**, které vám umožní vytvářet, umisťovat a seskupovat tvary.

## Krok 2: Vytvoření prázdného dokumentu a DocumentBuilderu

`Document` představuje soubor Word, zatímco `DocumentBuilder` poskytuje plynulé rozhraní pro vkládání obsahu.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Proč je to důležité*: Builder sleduje bod vkládání, takže jakýkoli tvar, který přidáte, se objeví tam, kde právě stojí kurzor.

## Krok 3: Definování jednotlivých tvarů

### 3.1 Obdélníkový tvar

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Kružnice (elipsa) tvar

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Proč je to důležité*: Nastavením `Left` umístíte kružnici relativně k počátku obdélníku, což určuje, jak se dva tvary překrývají po seskupení.

## Krok 4: Seskupení tvarů dohromady

Aspose.Words poskytuje metodu `InsertGroupShape`, která přijímá pole objektů `Shape` a vrací nový nadřazený `Shape`, který je obsahuje.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Co skupina dělá

* Všechny podřízené tvary se pohybují společně, když skupinu v Wordu přetáhnete.
* Změna velikosti skupiny proporcionálně škáluje každý podřízený tvar.
* Stále můžete přistupovat k jednotlivým členům pomocí `group.GetChildNodes(NodeType.Shape, true)`, pokud později potřebujete jemnější kontrolu.

## Krok 5: Uložení dokumentu

Nakonec zapíšete dokument na disk. Můžete zvolit libovolný podporovaný formát (`.docx`, `.pdf`, `.html` atd.). Zde ukládáme jako Word dokument:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Když otevřete `GroupShapeExample.docx` v Microsoft Word, uvidíte obdélník s částečně překrývající se kružnicí, oba uzamčené uvnitř jediné skupiny.

## Kompletní, spustitelný příklad

Níže je kompletní program, který můžete zkopírovat, vložit a spustit bez úprav (kromě licence, pokud ji máte).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Očekávaný výstup

Spuštění programu vypíše potvrzovací řádek, například:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Otevření vygenerovaného `.docx` ukáže seskupené tvary přesně tak, jak bylo popsáno.

## Časté otázky a řešení okrajových případů

| Otázka | Odpověď |
|----------|--------|
| **Mohu seskupit více než dva tvary?** | Ano. Předáte libovolný počet objektů `Shape` metodě `InsertGroupShape`. |
| **Co když potřebuji vnořené skupiny?** | Vytvořte skupinu, pak s touto skupinou zacházejte jako s tvarem a předáte ji dalšímu volání `InsertGroupShape`. |
| **Bude skupina fungovat ve starších verzích Wordu (např. Word 2003)?** | Aspose.Words ukládá skupinu pomocí schématu Office Open XML, který je podporován Word 2007+. Pro starší soubory `.doc` musíte nejprve převést dokument do novějšího formátu. |
| **Jak odskupit programově?** | Projděte `group.GetChildNodes(NodeType.Shape, true)` a vložte každé dítě zpět do dokumentu, poté odstraňte skupinový tvar. |
| **Má seskupování vliv na výkon při velkém počtu skupin?** | Samotné seskupování je levné; výkonové problémy nastanou jen při práci s tisíci tvary, kdy byste měli zvážit zjednodušení rozvržení. |

## Profesionální tipy pro robustní seskupování tvarů

* **Nastavte `WrapType`** u každého podřízeného tvaru, pokud po seskupení potřebujete specifické chování obtékání textu.
* **Použijte `RelativeHorizontalPosition`** a `RelativeVerticalPosition` k tomu, aby skupina reagovala na okraje stránky nebo sloupce.
* **Použijte transparentní výplň** (`FillColor = System.Drawing.Color.Transparent`) pro skupinu, pokud nechcete, aby jakákoli barva pozadí zasahovala do podkladového obsahu.
* **Licencujte co nejdříve**: Zavolejte `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` před vytvořením jakéhokoli dokumentu, aby se zabránilo evaluačním vodoznakům.

## Závěr

V tomto tutoriálu jste se naučili **jak seskupit tvary ve Wordu** pomocí knihovny Aspose.Words C#. Probrali jsme vytváření jednotlivých tvarů, jejich umisťování, použití **InsertGroupShape method** a uložení výsledku. S poskytnutým kódem nyní můžete automatizovat tvorbu složitých diagramů, generovat firemní šablony nebo vytvářet dynamické zprávy, které udržují související grafiku pohromadě.

Dále prozkoumejte související témata, jako je **přidání textu do seskupeného tvaru**, **aplikace animačních efektů** nebo **export seskupeného dokumentu do PDF** — všechny dosažitelné pomocí stejného **Aspose.Words shape grouping** API.

Šťastné kódování a nebojte se experimentovat s různými tvary, barvami a hierarchiemi skupin, aby vyhovovaly vašim potřebám automatizace dokumentů!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vlastních projektech.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}