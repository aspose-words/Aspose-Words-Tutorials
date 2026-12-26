---
category: general
date: 2026-12-20
description: Vytvořte prázdný dokument Word v Javě pomocí Aspose.Words a naučte se,
  jak vložit tlačítko příkazu ActiveX, nastavit rozměry tlačítka a uložit soubor.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: cs
lastmod: 2026-12-20
og_description: Vytvořte prázdný dokument Word v Javě pomocí Aspose.Words, poté vložte
  tlačítko ActiveX, nastavte jeho rozměry a uložte výsledek.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Vytvořte prázdný dokument Word a přidejte ActiveX tlačítko v Javě
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /cs/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte prázdný dokument Word a přidejte ActiveX tlačítko v Javě

Pokud potřebujete **vytvořit prázdný dokument Word** v Javě, tento návod vám ukáže, jak na to pomocí Aspose.Words. Také se naučíte **jak vložit ActiveX tlačítko**, nastavit jeho velikost a uložit finální soubor. Kroky fungují s jakýmkoli aktuálním JDK a s bezplatnou zkušební verzí Aspose.Words pro Java.

Programatické vytvoření souboru Word vám ušetří ruční formátování a umožní automatizovanou tvorbu reportů. Na konci tohoto tutoriálu budete mít soubor `.docx`, který obsahuje ActiveX příkazové tlačítko s popiskem „Click Me“.

## Požadavky

- Java 17 nebo novější nainstalováno
- Maven nebo Gradle pro správu závislostí
- Licence Aspose.Words pro Java (nebo evaluační verze)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Základní znalost programování v Javě

> **Tip:** Když spustíte příklad poprvé, Aspose.Words zapíše dočasný licenční soubor. Uchovejte soubor vedle vašeho zkompilovaného JAR souboru, aby se předešlo varování o evaluaci.

## Vytvoření prázdného dokumentu Word pomocí Aspose.Words

Prvním krokem je vytvořit objekt `Document`. Prázdný `Document` představuje zcela nový soubor Word, který neobsahuje žádné odstavce, tabulky ani jiné prvky.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` poskytuje plynulé API pro přidávání obsahu, vkládání ovládacích prvků a navigaci ve stromu dokumentu. V tomto okamžiku je soubor stále v paměti; nic nebylo zapsáno na disk.

## Jak vložit ActiveX tlačítko do dokumentu Word

Aspose.Words vystavuje třídu `Forms2OleControl` pro práci se staršími ActiveX ovládacími prvky. Následující volání vytvoří ovládací prvek **CommandButton** a umístí kurzor na místo vložení.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Metoda `insertForms2OleControl` vrací referenci, kterou můžete nakonfigurovat před uložením dokumentu. Toto je jádro **jak vložit activex tlačítko** do souboru Word pomocí Javy.

## Jak nastavit rozměry tlačítka

Tlačítko, které je příliš malé nebo špatně zarovnané, vypadá neprofesionálně. Můžete upravit jeho šířku, výšku a souřadnice pomocí vlastností ovládacího prvku.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Tyto čtyři řádky spolehlivě odpovídají na **jak nastavit rozměry tlačítka**. Hodnoty jsou vyjádřeny v bodech (1 pt = 1/72 palce), což odpovídá internímu měřicímu systému Wordu.

## Nastavení popisku tlačítka

Text, který se zobrazí na tlačítku, je řízen vlastností `Caption`. Nastavení jasného popisku zlepšuje použitelnost.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Můžete nahradit `"Click Me"` libovolným řetězcem, který vyhovuje vaší aplikaci, například `"Submit"` nebo `"Generate Report"`.

## Uložení a ověření souboru Word

Nakonec dokument uložíte na disk. Soubor bude obsahovat prázdnou stránku a nově vložené ActiveX tlačítko.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Po spuštění programu otevřete `output/CommandButton.docx` v Microsoft Word. Měli byste vidět jednu stránku s tlačítkem umístěným na souřadnicích, které jste zadali. Kliknutí na tlačítko ve Wordu spustí výchozí chování ActiveX (což je obvykle žádná akce, pokud nepřipojíte makro).

### Očekávaný výstup

- Soubor pojmenovaný `CommandButton.docx` umístěný ve složce `output`.
- Dokument obsahuje jednu prázdnou stránku.
- ActiveX **CommandButton** je zobrazen na (100 pt, 150 pt) s velikostí 120 pt × 30 pt a popiskem „Click Me“.

## Kompletní, spustitelný příklad

Níže je kompletní zdrojový soubor, který můžete zkopírovat do svého IDE. Všechny potřebné importy jsou zahrnuty a kód následuje krok‑za‑krokem strukturu popsanou výše.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Časté otázky a okrajové případy

| Otázka | Odpověď |
|----------|--------|
| **Bude tlačítko fungovat ve všech verzích Wordu?** | CommandButton je starší ActiveX ovládací prvek podporovaný desktopovými verzemi Wordu na Windows. V Wordu pro macOS ani ve Word Online se nezobrazuje. |
| **Mohu programově přidat makro obsluhující kliknutí?** | Aspose.Words nevkládá VBA kód. Makro musíte přidat ručně nebo pomocí objektového modelu Wordu po vygenerování dokumentu. |
| **Co když potřebuji jiný typ ovládacího prvku?** | Nahraďte `Forms2OleControlType.COMMAND_BUTTON` libovolnou jinou hodnotou výčtu, například `CHECK_BOX` nebo `OPTION_BUTTON`. |
| **Jak změnit písmo nebo barvu tlačítka?** | Použijte metody `setFontName`, `setFontSize` a `setForeColor` na objektu `Forms2OleControl`. |
| **Existuje způsob, jak vložit tlačítko do existujícího dokumentu?** | Načtěte existující soubor pomocí `new Document("Existing.docx")` a poté postupujte podle stejných kroků vložení. |

## Další kroky

- Prozkoumejte techniky **create word document java** pro přidávání tabulek, obrázků a stylovaného textu.
- Kombinujte tlačítko s VBA makrem pro provedení vlastních akcí při kliknutí uživatele.
- Využijte funkci sloučení pošty (mail‑merge) v Aspose.Words k vytvoření personalizovaných dopisů, které obsahují ActiveX ovládací prvky.
- Pro multiplatformní řešení zvažte použití Content Controls (`StructuredDocumentTag`) místo ActiveX, které jsou podporovány ve Wordu pro web.

---

Podle tohoto tutoriálu nyní umíte **vytvořit prázdný dokument Word**, **vložit ActiveX příkazové tlačítko** a **nastavit rozměry tlačítka** pomocí Javy. Přístup funguje s jakýmkoli aktuálním JDK a poskytuje vám plnou programovou kontrolu nad soubory Word, což umožňuje automatizovanou generaci dokumentů pro reporty, formuláře a interaktivní šablony.

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní implementační přístupy ve vašich projektech.

- [Vytvořte prázdný dokument Word a přidejte ActiveX tlačítko (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Jak vložit příkazové tlačítko do dokumentu Word pomocí Javy](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Jak vytvořit prázdný dokument Word s Aspose.Words pro Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}