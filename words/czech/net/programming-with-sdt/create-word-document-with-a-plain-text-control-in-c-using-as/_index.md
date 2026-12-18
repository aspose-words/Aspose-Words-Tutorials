---
category: general
date: 2026-11-28
description: Rychle vytvořte dokument Word s ovládacím prvkem prostého textu. Naučte
  se krok za krokem, jak vložit SDT s prostým textem do souboru Word pomocí Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: cs
lastmod: 2026-11-28
og_description: Vytvořte dokument Word s ovládacím prvkem prostého textu v C#. Postupujte
  podle tohoto kompletního návodu pro přidání strukturovaných značek dokumentu pomocí
  Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Vytvořte Word dokument s ovládacím prvkem prostého textu – průvodce C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Vytvořte dokument Word s ovládacím prvkem prostého textu v C# pomocí Aspose.Words
url: /cs/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvoření Word dokumentu s ovládacím prvkem prostého textu v C# pomocí Aspose.Words

Pokud potřebujete **vytvořit Word dokument** obsahující interaktivní pole, tento průvodce vám ukáže, jak **vložit ovládací prvek prostého textu** (Structured Document Tag, nebo SDT) pomocí knihovny Aspose.Words. Na konci tutoriálu budete mít plně funkční soubor `.docx` s pojmenovaným ovládacím prvkem prostého textu připraveným pro zadání uživatelem.

Vytvoření Word dokumentu s ovládacím prvkem je běžná potřeba pro smlouvy, formuláře a šablony pro zachycení dat. Níže uvedené kroky pokrývají nastavení projektu, vysvětlení kódu a volitelné varianty, abyste mohli řešení přizpůsobit svým scénářům.

---

## Co budete potřebovat

- .NET 6.0 SDK nebo novější (kód také funguje s .NET Framework 4.7+)
- Visual Studio 2022 (nebo jakékoli C# IDE)
- Aspose.Words for .NET 23.11 nebo novější – můžete získat bezplatnou zkušební verzi nebo licencovanou kopii na [Aspose website](https://products.aspose.com/words/net/).
- Základní znalost C# a konceptu Structured Document Tags (SDT).

---

## Krok 1: Nastavení nového konzolového projektu

Začněte vytvořením nové konzolové aplikace. To izoluje příklad a usnadňuje jeho spuštění.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

Příkaz `dotnet add package` stáhne nejnovější NuGet balíček Aspose.Words, čímž zajistí, že máte API potřebná k **vytvoření Word dokumentu**.

---

## Krok 2: Napište kompletní C# program

Vytvořte soubor s názvem `Program.cs` (nebo nahraďte automaticky vygenerovaný) s následujícím obsahem. Kód je samostatný, takže jej můžete zkopírovat a vložit do svého projektu a okamžitě spustit.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Proč je každá část důležitá

| Řádek | Důvod |
|------|--------|
| `new Document()` | Začíná s čistým plátnem pro **vytvoření Word dokumentu**. |
| `new DocumentBuilder(doc)` | Poskytuje plynulé API pro vkládání uzlů bez ručního spravování DOM. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Jedná se o hlavní operaci, která **vloží ovládací prvek prostého textu** do souboru. |
| `sdt.Title = "CustomerName"` | Názvy jsou používány Wordem k programové identifikaci ovládacího prvku a pro přístupnost. |
| `builder.InsertNode(sdt)` | Umístí ovládací prvek na požadované místo v toku dokumentu. |
| `builder.Writeln("Enter name here")` | Poskytuje užitečný zástupný text; můžete jej nahradit libovolnou výchozí hodnotou. |
| `doc.Save(outputPath)` | Ukládá operaci **vytvoření Word dokumentu** do souboru `.docx`, který lze otevřít v Microsoft Word nebo v jakémkoli kompatibilním prohlížeči. |

---

## Krok 3: Spusťte program a ověřte výsledek

Spusťte aplikaci:

```bash
dotnet run
```

Měli byste vidět výstup v konzoli:

```
Word document saved to: SDT.docx
```

Otevřete `SDT.docx` v Microsoft Word. Všimnete si ovládacího prvku prostého textu s názvem **CustomerName**, který obsahuje text **Enter name here**. Ovládací prvek se chová jako běžné textové pole, ale Word jej rozpozná jako Structured Document Tag, což umožňuje další automatizaci (např. vazbu dat nebo odeslání formuláře).

---

## Krok 4: Volitelné úpravy

### 4.1 Změna typu ovládacího prvku

Pokud potřebujete bohatší vstup (rich text, rozbalovací seznam, zaškrtávací políčko), nahraďte `SdtType.PlainText` jinou hodnotou výčtu:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Nastavení výchozí hodnoty místo zástupného textu

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Uložení do jiných formátů

Aspose.Words může exportovat do PDF, HTML a dalších formátů:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Přidání ovládacího prvku do existujícího dokumentu

Pokud již máte šablonu (`Template.docx`), načtěte ji místo vytvoření nového `Document`:

```csharp
Document doc = new Document("Template.docx");
```

Všechny následující kroky zůstávají stejné, což vám umožní **vložit ovládací prvek prostého textu** do libovolného předem existujícího Word souboru.

---

## Časté úskalí a tipy pro profesionály

- **Licencování** – Aspose.Words funguje v režimu zkušební verze s vodoznakem. Použijte platnou licenci před nasazením produkčního kódu, aby se vodoznak odstranil a odemkla se plná výkonnost.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Kompatibilita verzí** – Ukázané API funguje s Aspose.Words 23.11+. Starší verze mohou používat jiné konstruktory; v případě kompilacních chyb si prostudujte poznámky k vydání.  
- **Bezpečnost vláken** – objekty `Document` nejsou bezpečné pro více vláken. Vytvořte samostatnou instanci pro každé vlákno při generování mnoha dokumentů paralelně.  
- **Konvence pojmenování** – Používejte smysluplné hodnoty `Title` pro SDT; panel ovládacích prvků ve Wordu zobrazuje tyto názvy, což usnadňuje následné zpracování (např. hromadná korespondence).

---

## Očekávaný výstup

| Soubor | Popis |
|------|-------------|
| `SDT.docx` | Word soubor obsahující jediný ovládací prvek prostého textu s názvem **CustomerName** a zástupným textem **Enter name here**. |
| Console | Konzole vypíše cestu uložení, čímž potvrdí úspěšnou operaci **vytvoření Word dokumentu**. |

Níže je snímek obrazovky výsledného dokumentu (obrázek slouží jen k ilustraci; skutečný ovládací prvek je interaktivní).

![Vytvoření Word dokumentu s ovládacím prvkem prostého textu](/images/sdt-screenshot.png "Word dokument zobrazující ovládací prvek prostého textu s názvem CustomerName")

*Alternativní text obrázku: “Vytvoření Word dokumentu s ovládacím prvkem prostého textu zobrazeným v Microsoft Word”.*

---

## Závěr

Nyní víte, jak programově **vytvořit Word dokument** a **vložit ovládací prvek prostého textu** pomocí Aspose.Words pro .NET. Kompletní příklad ukazuje nastavení projektu, nezbytné volání API a několik možností přizpůsobení, které můžete využít pro automatizaci formulářů v reálném světě.

---

## Další kroky

- Prozkoumejte další typy SDT, jako je `DropdownList` nebo `DatePicker`, pro vytvoření bohatších formulářů.  
- Kombinujte tento přístup s Aspose.Pdf pro generování víceroformátových reportů, které sdílejí stejný datový model.  
- Prozkoumejte XML strukturu Wordu (`doc.MainDocumentPart`), pokud potřebujete manipulovat s ovládacími prvky mimo vyšší úroveň API.  

Neváhejte experimentovat s kódem, upravovat názvy a integrovat řešení do větších pipeline pro generování dokumentů. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit prázdný Word dokument a vložit ovládací prvek prostého textu pomocí Aspose.Words pro .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [Jak vložit ovládací prvek prostého textu do Word dokumentu pomocí Aspose.Words API pro .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [Jak přidat ovládací prvek a vytvořit Word dokument s Aspose – kompletní](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}