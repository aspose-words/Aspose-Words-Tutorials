---
category: general
date: 2026-11-28
description: Naučte se, jak vložit ActiveX tlačítko příkazu do dokumentu Word pomocí
  C#. Přidejte tlačítko příkazu, nastavte popisek tlačítka a vytvořte interaktivní
  tlačítko pomocí Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: cs
lastmod: 2026-11-28
og_description: Jak vložit ActiveX tlačítko příkazu do dokumentu Word pomocí C#. Postupujte
  podle krok‑za‑krokem průvodce, abyste přidali tlačítko, nastavili jeho popisek a
  vytvořili interaktivní tlačítko.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Jak vložit tlačítko ActiveX do dokumentu Word (C#) – kompletní průvodce
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Jak vložit ActiveX tlačítko do dokumentu Word (C#)
url: /cs/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak vložit ActiveX tlačítko do dokumentu Word (C#)

Pokud potřebujete vědět **jak vložit ActiveX** ovládací prvky do souboru Word, tento průvodce vám ukáže přesné kroky s Aspose.Words pro .NET. **Přidáte tlačítko příkazu**, **nastavíte popisek tlačítka** a **vytvoříte interaktivní tlačítko**, které funguje při otevření dokumentu.

Vytvoření interaktivního tlačítka v dokumentu Word je užitečné pro formuláře, šablony nebo jakýkoli scénář, kde koncoví uživatelé musí spustit makro nebo externí akci. Následující sekce vás provede každým detailem, od nastavení projektu až po testování finálního souboru *.docx*.

## Požadavky

- .NET 6.0 SDK nebo novější nainstalováno  
- Visual Studio 2022 (nebo jakékoli IDE podporující C#)  
- Aktivní licence Aspose.Words pro .NET (zdarma zkušební verze funguje pro hodnocení)  
- Základní znalost C# a konceptů dokumentu Word  

Kromě **Aspose.Words** nejsou vyžadovány žádné další balíčky NuGet.

## Krok 1: Nastavte Aspose.Words ve svém projektu

1. Vytvořte nový konzolový projekt:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Přidejte balíček Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Otevřete vygenerovaný soubor `Program.cs`; pro jednoduchost budete psát veškerý kód právě zde.

> **Tip:** Pokud máte placenou licenci, zavolejte `License license = new License(); license.SetLicense("Aspose.Words.lic");` na začátku `Main`, aby se zabránilo vodoznakům z hodnocení.

## Krok 2: Vytvořte nový prázdný dokument

Prvním krokem **jak vložit ActiveX** je mít objekt `Document`, se kterým můžete pracovat.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` umisťuje kurzor, vkládá text, obrázky a, co je pro nás důležité, ActiveX ovládací prvky.

## Krok 3: Přidejte tlačítko příkazu (krok „přidat tlačítko příkazu“)

ActiveX ovládací prvky se vkládají pomocí metody `InsertForms2OleControl`. Zde umístíme **tlačítko příkazu** na konkrétní místo na stránce.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Hodnota výčtu `OleControlType.CommandButton` říká Aspose.Words, aby vytvořil tlačítko, které může vyvolat události kliknutí, když je dokument otevřen ve Wordu.

## Krok 4: Nastavte popisek tlačítka (krok „nastavit popisek tlačítka“)

Tlačítko bez popisku je matoucí. Použijte vlastnost `Caption` k definování textu, který uživatelé vidí.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Můžete také upravit další vizuální vlastnosti jako `ForeColor`, `BackColor` nebo `Font`. Tyto vlastnosti jsou součástí třídy `Forms2OleControl` a chovají se jako standardní WinForms ovládací prvky.

## Krok 5: Uložte dokument obsahující tlačítko

Nyní, když je tlačítko nakonfigurováno, uložte dokument na disk.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Když otevřete `CommandButton.docx` v Microsoft Word, uvidíte klikatelné tlačítko s popiskem **Click Me!**. Pokud bezpečnost makra umožní, kliknutí na tlačítko vyvolá výchozí akci (kterou můžete později přiřadit k VBA makru).

## Krok 6: Vytvořte interaktivní tlačítko – testování výsledku

1. Otevřete uložený soubor v Microsoft Word.  
2. Pokud je **Design Mode** vypnutý, uvidíte normální tlačítko, které lze kliknout.  
3. Přepněte do **Design Mode** (Developer → Design Mode) pro úpravu jeho vlastností nebo přiřazení makra.

> **Proč to funguje:** ActiveX ovládací prvek je uložen jako OLE objekt uvnitř balíčku *.docx*. Word interpretuje OLE data a vykreslí ovládací prvek za běhu, čímž vám poskytne živý, interaktivní UI prvek.

## Časté úskalí při učení, jak vložit ActiveX

| Symptom | Příčina | Oprava |
|---------|---------|--------|
| Tlačítko se ve Wordu nezobrazuje | Souřadnice obdélníku jsou mimo okraje stránky | Použijte `builder.PageSetup` k získání rozměrů stránky a udržujte obdélník uvnitř nich |
| Popisek je prázdný | Vlastnost `Caption` nastavena po uložení dokumentu | Vždy nastavte `Caption` **před** voláním `doc.Save` |
| Bezpečnostní varování při otevření | Nastavení zabezpečení makra/ActiveX ve Wordu | Upozorněte uživatele, aby povolili ActiveX ovládací prvky pro umístění dokumentu, nebo dokument digitálně podepište |
| Ovládací prvek vypadá deformovaně | Nesprávný poměr šířky/výšky | Upravte hodnoty `RectangleF` tak, aby zachovaly správný poměr stran (např. 120 × 30 bodů) |

## Kompletní zdrojový kód – vytvořte tlačítko v dokumentu Word v jednom souboru

Níže je kompletní spustitelný program, který demonstruje **jak vložit ActiveX**, **přidat tlačítko příkazu**, **nastavit popisek tlačítka** a **vytvořit interaktivní tlačítko**. Uložte jej jako `Program.cs` a spusťte `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Očekávaný výstup:** Po spuštění programu konzole vypíše cestu k souboru a otevření vygenerovaného `CommandButton.docx` zobrazí tlačítko s popiskem **Click Me!** umístěné 100 pt od levého a horního okraje stránky.

## Rozšiřte řešení – další kroky

Nyní, když víte **jak vložit ActiveX** a máte funkční příklad **vytvořit tlačítko v dokumentu Word**, můžete zkoumat:

- **Přiřazení VBA makra** k tlačítku (`commandButton.OnClick = "MyMacro"` přes editor makra ve Wordu)  
- **Přidání dalších ActiveX ovládacích prvků** jako `CheckBox`, `ComboBox` nebo `TextBox` (změňte výčet `OleControlType`)  
- **Styling tlačítka**

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak přidat ActiveX tlačítko do dokumentu Word s Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Vytvořte dokument Word s ActiveX tlačítkem – průvodce pro C#](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}