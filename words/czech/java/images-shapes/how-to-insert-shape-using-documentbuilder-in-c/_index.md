---
category: general
date: 2026-11-28
description: Vložte tvar pomocí DocumentBuilder v C# pro vytvoření seskupených tvarů
  v souboru DOCX. Postupujte podle tohoto podrobného návodu Aspose.Words s kompletním
  kódem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: cs
lastmod: 2026-11-28
og_description: Vložte tvar pomocí DocumentBuilder v C# pro vytvoření seskupených
  obdélníkových tvarů v souboru DOCX. Naučte se celý kód, proč je každý krok důležitý,
  a jak jej rozšířit.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Vložení tvaru pomocí DocumentBuilder v C# – kompletní průvodce
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Jak vložit tvar pomocí DocumentBuilder v C#
url: /cs/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vložit tvar pomocí DocumentBuilder v C#

Pokud potřebujete **vložit tvar pomocí DocumentBuilder** do souboru .docx, tento tutoriál vám přesně ukáže, jak to provést s Aspose.Words pro .NET. Ať už generujete smlouvy, zprávy nebo vlastní diagramy, naučíte se vytvořit skupinový tvar, přidat obdélník a uložit výsledek – vše během několika stručných řádků C#.

Práce s tvary se stane přímou, jakmile pochopíte vztah mezi **DocumentBuilder**, **GroupShape** a jednotlivými objekty **Rectangle shape**. Na konci tohoto průvodce budete mít znovupoužitelný úryvek kódu, budete vědět, proč je každé volání potřeba, a budete připraveni přizpůsobit vzor pro jiné typy tvarů.

## Požadavky

* Nainstalovaný .NET 6.0 (nebo novější).
* Platná licence Aspose.Words pro .NET nebo dočasná evaluační licence.
* Základní znalost C# a Visual Studio (nebo libovolného IDE, které preferujete).

Žádné další NuGet balíčky nejsou vyžadovány nad rámec `Aspose.Words`.

## Co tutoriál pokrývá

* Vytvoření prázdného `Document` a `DocumentBuilder`.
* Vložení **group shape**, který funguje jako kontejner.
* Přidání **rectangle shape** do kontejneru.
* Uložení dokumentu na disk.
* Rozšíření vzoru na jiné typy tvarů.

Uvidíte kompletní spustitelný program a krátkou diskusi o účelu každého kroku.

## Krok 1: Nastavení projektu a import jmenných prostorů

Vytvořte nový konzolový projekt a přidejte odkaz na Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

V souboru `Program.cs` importujte požadované jmenné prostory:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Tyto jmenné prostory vám poskytují přístup k `Document`, `DocumentBuilder` a třídám souvisejícím s tvary potřebnými pro **vkládání tvarů v C#**.

## Krok 2: Inicializace dokumentu a DocumentBuilder

První věc, kterou uděláte, když chcete **vložit tvar pomocí DocumentBuilder**, je vytvořit prázdný `Document` a připojit k němu `DocumentBuilder`. Builder poskytuje plynulé metody pro přidávání obsahu, včetně tvarů.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Proč je to důležité*: `Document` představuje celý Word soubor v paměti. `DocumentBuilder` je hlavní API pro naplňování tohoto dokumentu. Bez builderu nemůžete volat `InsertShape` ani `InsertGroupShape`.

## Krok 3: Vložení group shape jako kontejneru

**Group shape** seskupuje více kreslicích objektů, aby se pohybovaly a měřily společně. To je užitečné pro složené diagramy nebo když chcete zacházet s několika tvary jako s jednou jednotkou.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` vrací objekt `GroupShape` umístěný na aktuální pozici kurzoru. Později můžete upravit jeho velikost, pozici nebo rotaci.

## Krok 4: Vložení rectangle shape a přidání do skupiny

Nyní přidáme **rectangle shape** — jeden z nejčastějších typů tvarů. Můžete nahradit `ShapeType.RECTANGLE` jakýmkoli jiným `ShapeType` (např. `ELLIPSE`, `POLYLINE`) pro vytvoření různých grafických prvků.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Proč používáme `AppendChild`*: Obdélník je vytvořen v hlavní části dokumentu, ale chceme, aby patřil do skupiny. `AppendChild` přesune obdélník do interní kolekce skupiny, čímž zajistí, že zdědí transformace skupiny.

Můžete také nastavit barvu výplně, styl čáry nebo text uvnitř obdélníku:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Tyto volitelné nastavení ukazují, jak přizpůsobit vzhled tvaru.

## Krok 5: Uložení dokumentu

Nakonec dokument uložte na disk. Metoda `Save` automaticky zapíše soubor DOCX, včetně všech seskupených tvarů.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Když otevřete vygenerovaný soubor v Microsoft Word, uvidíte jediný seskupený objekt obsahující světle modrý obdélník označený „Demo“.

## Kompletní, spustitelný příklad

Níže je kompletní program, který můžete zkopírovat, vložit a spustit. Obsahuje všechny výše uvedené kroky a několik užitečných komentářů.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Očekávaný výstup

Spuštěním programu se vytvoří `GroupShape.docx`. Otevřením souboru se zobrazí:

* Jeden **group shape** obsahující jeden **rectangle shape**.
* Obdélník má rozměry 100 pt × 50 pt, je vyplněn světle modrou barvou, má tmavě modrý okraj a text „Demo“.
* Skupinu lze vybrat jako celek a měnit její velikost nebo rotaci, což ovlivní obdélník rovnoměrně.

## Rozšíření vzoru

### Přidání dalších tvarů

Můžete připojit další tvary (např. `ShapeType.Ellipse`) ke stejné `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Změna umístění skupiny

Po přidání všech podřízených tvarů můžete chtít přesunout celou skupinu:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Použití jiných typů tvarů

Aspose.Words podporuje mnoho hodnot `ShapeType`, jako jsou `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Nahraďte `ShapeType.Rectangle` jakýmkoli jiným členem výčtu pro získání různých vizuálů.

## Časté problémy a tipy pro profesionály

| Problém | Proč k tomu dochází | Řešení |
|-------|----------------|-----|
| Tvary se zobrazují na špatné stránce | Kurzor builderu byl přesunut před vložením skupiny | Zavolejte `builder.MoveToDocumentEnd()` nebo nastavte `builder.CurrentParagraph` před `InsertGroupShape`. |
| Skupina neobsahuje tvar | Volali jste `InsertShape` po skupině, ale zapomněli na `AppendChild` | Vždy použijte `groupShape.AppendChild(shape)` pro připojení tvaru ke skupině. |
| Uložený soubor je poškozen | Chybějící licence vede k evaluačním vodoznakům, které soubor zkracují | Použijte platnou licenci (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Závěr

Nyní víte, jak **vložit tvar pomocí DocumentBuilder** pro tvorbu seskupených grafických prvků ve Word dokumentu v C#. Kompletní řešení vytvoří `GroupShape`, přidá `Rectangle shape`, přizpůsobí jeho vzhled a uloží soubor. Odtud můžete experimentovat s dalšími typy tvarů, více skupinami nebo dynamickým umístěním podle vašich potřeb generování dokumentů.

---

*Další kroky*: Prozkoumejte transformace **group shape** (rotace, škálování), vložte **obrázky** do skupin nebo vytvořte diagramy ve stylu flow‑chart kombinací několika tvarů. Všechny tyto staví na stejných základech **Aspose.Words DocumentBuilder**, které jsou zde předvedeny.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobným vysvětlením krok za krokem, aby vám pomohl zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vložit tvar a seskupit více tvarů pomocí Aspose.Words DocumentBuilder v C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Vytvoření Group Shape v dokumentu Word pomocí Aspose.Words pro .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Vkládání obsahu pomocí DocumentBuilder v Aspose.Words pro .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}