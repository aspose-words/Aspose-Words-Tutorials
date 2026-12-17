---
category: general
date: 2026-11-28
description: Naučte se, jak přidávat ActiveX ovládací prvky v C# — vložit ActiveX
  ovládací prvek, přidat tlačítko příkazu a uložit dokument jako DOCX. Podrobný návod
  krok za krokem pro interaktivní soubory Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: cs
lastmod: 2026-11-28
og_description: Jak přidat ActiveX ovládací prvky v C# — vložit ActiveX ovládací prvek,
  přidat tlačítko příkazu a uložit dokument jako DOCX. Postupujte podle tohoto kompletního
  průvodce pro interaktivní soubory Word.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Jak přidat ActiveX ovládací prvky do dokumentu Word pomocí C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Jak přidat ActiveX ovládací prvky do dokumentu Word pomocí C#
url: /cs/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak přidat ActiveX ovládací prvky do dokumentu Word pomocí C#

Pokud potřebujete **how to add activex** do souboru Microsoft Word, tento průvodce vám ukáže přesné kroky. Uvidíte, jak vložit ActiveX ovládací prvek, přidat tlačítko příkazu a nakonec **save document as docx** bez opuštění IDE.

Přidání interaktivního tlačítka do dokumentu Word je běžná požadavek, když chcete, aby uživatelé spouštěli makra nebo externí procesy přímo ze souboru. V následujících sekcích pokrýváme vše, co potřebujete – včetně předpokladů, kompletního výpisu kódu a tipů pro řešení okrajových případů.

## Předpoklady

* .NET 6.0 nebo novější (příklad funguje s .NET Core a .NET Framework)
* Licence pro **Aspose.Words for .NET** (zdarma zkušební verze funguje pro hodnocení)
* Visual Studio 2022 nebo jakýkoli editor kompatibilní s C#
* Základní znalost C# a objektového modelu Wordu

> **Pro tip:** Nainstalujte NuGet balíček Aspose.Words pomocí `dotnet add package Aspose.Words`, abyste se vyhnuli ručnímu zpracování DLL.

## Krok 1: Nastavení projektu a importování jmenných prostorů

Vytvořte novou konzolovou aplikaci a přidejte požadované `using` direktivy. Tento krok připraví prostředí pro práci s dokumenty Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Jmenný prostor `Aspose.Words` poskytuje třídy `Document`, `DocumentBuilder` a `Forms2OleControl`, které použijeme k **insert activex control**.

## Krok 2: Vytvoření prázdného dokumentu Word

První akční řádek v tutoriálu vytvoří nový, prázdný objekt dokumentu. Tento objekt představuje celý soubor `.docx` v paměti.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Vytvoření nového `Document` zajišťuje, že žádné skryté formátování nezasahuje do ActiveX ovládacího prvku, který později přidáme.

## Krok 3: Inicializace DocumentBuilderu

`DocumentBuilder` je plynulé API Aspose.Words pro vkládání obsahu. Jeho inicializace propojí builder s dokumentem, který jsme právě vytvořili.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Mít builder nám umožňuje umístit kurzor, přidávat odstavce a především **add interactive button** prvky.

## Krok 4: Vložení ActiveX tlačítka příkazu

Nyní skutečně **add command button**—ActiveX ovládací prvek, který se zobrazuje jako klikatelné tlačítko uvnitř Wordu. Metoda `InsertForms2OleControl` vrací objekt `Forms2OleControl`, který můžeme nakonfigurovat.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Hodnota výčtu `Forms2OleControlType.CommandButton` říká Aspose.Words, aby vytvořil standardní Windows tlačítko příkazu. Pokud potřebujete jiný ovládací prvek (např. zaškrtávací políčko), nahraďte výčet odpovídajícím způsobem.

### Proč použít Forms2OleControl?

* **Compatibility** – ActiveX ovládací prvky jsou plně podporovány Microsoft Wordem na Windows.
* **Interactivity** – Uživatelé mohou kliknout na tlačítko pro spuštění makra, otevření URL nebo provedení COM objektu.
* **Portability** – Ovládací prvek je uložen uvnitř balíčku `.docx`, takže soubor zůstává jediným, samostatným dokumentem.

## Krok 5: Nastavení popisku tlačítka

Tlačítko bez textu je matoucí. Metoda `SetCaption` definuje popisek, který uživatel vidí.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Můžete také upravit další vlastnosti, jako je velikost, písmo nebo název makra. Pro rychlou ukázku stačí popisek „Click Me“.

## Krok 6: Uložení dokumentu jako soubor DOCX

Nakonec **save document as docx**. Metoda `Save` zapíše reprezentaci v paměti na disk a vloží ActiveX ovládací prvek do souboru.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Soubor `ActiveXExample.docx` nyní obsahuje interaktivní tlačítko, které funguje v Microsoft Wordu (pouze Windows). Otevřením souboru ve Wordu se zobrazí klikatelné **add interactive button**.

> **Poznámka:** Pokud otevřete vygenerovaný soubor na macOS nebo v Office Online, ActiveX ovládací prvek bude zobrazen jako deaktivovaný, protože tyto platformy ActiveX nepodporují.

## Kompletní, spustitelný příklad

Spojením všech částí dohromady zde máte kompletní program, který můžete zkopírovat, vložit a spustit:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Očekávaný výstup

Spuštěním programu se vytiskne:

```
Document created successfully: ActiveXExample.docx
```

Když otevřete `ActiveXExample.docx` v Microsoft Wordu (Windows), uvidíte tlačítko s popiskem **Click Me**. Kliknutí nic neprovede, protože není přiřazeno žádné makro, ale ovládací prvek je plně funkční a může být později propojen s VBA makrem.

## Běžné varianty a okrajové případy

| Scénář | Jak to řešit |
|----------|------------------|
| **Add a macro to the button** | Po vložení ovládacího prvku použijte objektový model Wordu (`Microsoft.Office.Interop.Word`) k přiřazení názvu makra pomocí `commandButton.MacroName = "MyMacro"` (vyžaduje COM interop). |
| **Change button size** | Zavolejte `commandButton.SetSize(width, height)`, kde šířka a výška jsou měřeny v bodech. |
| **Insert other ActiveX types** | Nahraďte `Forms2OleControlType.CommandButton` za `Forms2OleControlType.CheckBox`, `ComboBox` atd. |
| **Target non‑Windows platforms** | ActiveX je pouze pro Windows; zvažte použití obsahových ovládacích prvků (`InsertContentControl`) pro multiplatformní interaktivitu. |
| **Multiple buttons in one document** | Opakujte kroky 3‑5 pro každé tlačítko a podle potřeby posouvejte kurzor builderu (`builder.Writeln();`). |

## Pro tipy pro robustní implementaci

* **Dispose objects** – Zabalte `Document` a `DocumentBuilder` do `using` bloků, pokud pracujete ve větší aplikaci, aby se rychle uvolnily neřízené prostředky.
* **Version compatibility** – Aspose.Words 24.10+ plně podporuje vkládání ActiveX. Starší verze mohou vyžadovat jiný API volání.
* **Testing** – Vždy testujte vygenerovaný DOCX na cílové verzi Wordu, protože bezpečnostní nastavení mohou ve výchozím nastavení blokovat ActiveX ovládací prvky.
* **Security** – Pokud dokument distribuujete externě, podepište makro (pokud existuje) a informujte uživatele, že soubor obsahuje komponenty ActiveX.

## Závěr

Nyní víte, **how to add activex** ovládací prvky do dokumentu Word pomocí C#. Tutoriál pokryl vytvoření dokumentu, **insert activex control**, **add command button**, přizpůsobení popisku tlačítka a **save document as docx**. S kompletním, spustitelným kódem můžete začít vytvářet interaktivní Word soubory pro interní nástroje, zprávy nebo formuláře pro zadávání dat.

### Další kroky

* Prozkoumejte události **add interactive button** propojením s VBA makrem.
* Nahraďte tlačítko příkazu jinými typy ActiveX, jako je **insert activex control** → `Forms2OleControlType.CheckBox`.
* Kombinujte ActiveX ovládací prvky s obsahovými ovládacími prvky **Aspose.Words** pro bohatší uživatelský zážitek.
* Prohlédněte si dokumentaci Aspose.Words na téma [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) pro podrobnější přizpůsobení.

Neváhejte experimentovat s kódem, přizpůsobit jej svému workflow a sdílet své výsledky v komentářích!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}