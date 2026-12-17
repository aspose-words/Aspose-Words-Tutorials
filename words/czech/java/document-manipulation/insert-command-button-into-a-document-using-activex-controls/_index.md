---
category: general
date: 2026-12-01
description: Vložte příkazové tlačítko do dokumentu pomocí ActiveX. Naučte se, jak
  přidat interaktivní tlačítko, nastavit text tlačítka a přidat ActiveX ovládací prvek
  během několika kroků.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: cs
lastmod: 2026-12-01
og_description: Vložení příkazového tlačítka pomocí ActiveX ovládacích prvků. Tento
  návod ukazuje, jak rychle přidat interaktivní tlačítko, nastavit text tlačítka a
  přidat ActiveX ovládací prvek.
og_image_alt: Diagram of a document with an inserted command button
og_title: Vložení příkazového tlačítka s ActiveX – průvodce krok za krokem
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Vložení příkazového tlačítka do dokumentu pomocí ovládacích prvků ActiveX
url: /cs/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vložení příkazového tlačítka do dokumentu pomocí ActiveX ovládacích prvků

Pokud potřebujete **vložit příkazové tlačítko** do dokumentu, tento tutoriál ukazuje celý proces. Uvidíte, jak přidat interaktivní tlačítko, nastavit jeho popisek a vložit ActiveX ovládací prvek pomocí několika řádků kódu.

Mnoho vývojářů se ptá, **jak přidat tlačítko** do rozvržení ve stylu Wordu, aniž by otevřeli celé uživatelské rozhraní. Na konci tohoto průvodce budete mít znovupoužitelný úryvek, který funguje s libovolnou knihovnou builderu podporující OLE, a pochopíte úskalí velikosti, umístění a správy popisků.

## Požadavky

* Projekt .NET cílící na .NET 6 nebo novější (kód také funguje na .NET Framework 4.8).  
* Odkaz na knihovnu pro tvorbu dokumentů, která poskytuje `builder.insertForms2OleControl`.  
* Základní znalost C# a konceptů OLE/ActiveX.

Žádné další NuGet balíčky nejsou vyžadovány nad rámec samotné knihovny builderu.

## Vložení příkazového tlačítka pomocí builderu dokumentu

Prvním krokem je zavolat metodu `insertForms2OleControl` builderu. Tato metoda vytvoří OLE ovládací prvek typu **CommandButton** a vrátí instanci `Forms2OleControl`, kterou můžete dále konfigurovat.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Proč to funguje:**  
`InsertForms2OleControl` registruje ovládací prvek jako OLE objekt, který hostitelský dokument zachází jako s jakýmkoli jiným vloženým elementem. Metoda vrací silně typovaný obal (`Forms2OleControl`), který poskytuje vlastnosti jako `Caption`, `Enabled` a událostní háčky.

## Přidání interaktivního tlačítka do rozvržení

Po tom, co je ovládací prvek v dokumentu, můžete jej chtít vizuálně odlišit nebo připojit další UI chování. Builder obvykle poskytuje metody pro nastavení vlastností přímo na vráceném objektu.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Tip:** Když plánujete distribuovat dokument uživatelům, kteří mohou mít různá nastavení DPI obrazovky, upřednostněte jednotky v bodech (jak je ukázáno) místo pixelových hodnot. To zajistí, že tlačítko se správně škáluje napříč zařízeními.

## Nastavení textu tlačítka (popisek)

Jedním z nejčastějších požadavků je **nastavit text tlačítka**, aby uživatelé věděli, co ovládací prvek dělá. Vlastnost `Caption` řídí viditelný štítek na CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Pokud později potřebujete změnit popisek na základě podmínek za běhu, stačí přiřadit nový řetězec k `Caption`. Změna je uložena v OLE proudu, takže dokument zobrazí nový text při dalším otevření.

## Přidání ActiveX ovládacího prvku – závěrečné úvahy

Když **přidáváte ActiveX ovládací prvky**, mějte na paměti následující:

| Úvaha                         | Doporučení                                                |
|------------------------------|-----------------------------------------------------------|
| Security settings            | Zajistěte, aby hostitelská aplikace důvěřovala ActiveX ovládacímu prvku. |
| Compatibility                | Otestujte na nejnižší verzi Office, kterou chcete podporovat. |
| Event handling               | Většina builderů vám umožní připojit VBA nebo .NET události po vložení. |
| Serialization                | Uložte dokument po každé úpravě, aby nedošlo ke ztrátě dat. |

Níže je kompaktní verze, která kombinuje všechny kroky do jedné metody, kterou můžete znovu použít v celém projektu:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Jak přidat tlačítko** pomocí pomocníka:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Spuštěním programu se vytvoří dokument, který obsahuje plně funkční CommandButton připravený k interakci uživatele.

## Očekávaný výstup

Když otevřete vygenerovaný dokument v kompatibilním hostiteli (např. Microsoft Word), měli byste vidět:

* Obdélníkové tlačítko umístěné 200 pt od levého okraje a 100 pt od horního okraje.  
* Velikost tlačítka je 150 pt × 50 pt.  
* Štítek zobrazuje **Click Me** (nebo jakýkoli jiný zadaný popisek).

Kliknutí na tlačítko spustí jeho výchozí akci (obvykle zástupný makro), pokud k němu nepřipojíte vlastní kód události.

## Časté úskalí a jak se jim vyhnout

| Symptom                              | Příčina                              | Řešení |
|--------------------------------------|--------------------------------------|--------|
| Button appears as a blank box       | Host application blocks ActiveX      | Upravte nastavení zabezpečení nebo podepište ovládací prvek. |
| Caption does not show                | Wrong property (`Text` vs `Caption`) | Použijte `Caption` pro ovládací prvky CommandButton. |
| Button is misaligned                  | Mixing pixel and point units          | Držte se jednotek v bodech; builder očekává body. |

## Další kroky

* **Přidat akce interaktivního tlačítka** propojením ovládacího prvku s VBA makrem nebo .NET obslužnou rutinou události.  
* Prozkoumejte další ActiveX ovládací prvky (např. `CheckBox`, `ComboBox`) pomocí stejného vzoru `InsertForms2OleControl`.  
* Pokud potřebujete **přidat interaktivní tlačítko** napříč více stránkami, zabalte logiku vkládání do pomocné třídy, jak je ukázáno výše.

---

### Závěr

Nyní víte, jak **vložit příkazové tlačítko** do dokumentu, **přidat funkce interaktivního tlačítka**, **nastavit text tlačítka** a správně **přidat ActiveX ovládací prvek** pomocí jednoduchého C# úryvku. Experimentujte s různými velikostmi, popisky a vazbami událostí, abyste tlačítko přizpůsobili workflow vaší aplikace.

Šťastné programování a neváhejte sdílet své variace v komentářích!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční příklady kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Jak vložit ActiveX tlačítko do Wordu – nastavit popisek tlačítka](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Jak nastavit pozici tlačítka ve Word dokumentu pomocí Javy](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Vytvořit prázdný Word dokument a přidat ActiveX tlačítko (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}