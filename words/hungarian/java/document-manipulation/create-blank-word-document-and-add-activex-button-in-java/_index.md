---
category: general
date: 2026-12-20
description: Üres Word-dokumentum létrehozása Java-ban az Aspose.Words használatával,
  valamint az ActiveX parancsgomb beszúrásának, a gomb méreteinek beállításának és
  a fájl mentésének megtanulása.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: hu
lastmod: 2026-12-20
og_description: Üres Word-dokumentum létrehozása Java-ban az Aspose.Words használatával,
  majd ActiveX parancsgomb beszúrása, méretének beállítása és az eredmény mentése.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Create blank Word document and add ActiveX button in Java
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
url: /hu/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Üres Word dokumentum létrehozása és ActiveX gomb hozzáadása Java-ban

Ha **üres Word dokumentumot** szeretnél létrehozni Java-ban, ez az útmutató megmutatja, hogyan használhatod az Aspose.Words-ot. Emellett megtanulod, **hogyan illessz be egy ActiveX gombot**, beállítani a méretét, és elmenteni a végleges fájlt. A lépések bármelyik újabb JDK-val és az ingyenes Aspose.Words for Java próbaverzióval működnek.

A Word fájl programozott létrehozása megkímél a kézi formázástól, és lehetővé teszi az automatizált jelentéskészítést. A tutorial végére egy `.docx` fájlt kapsz, amely egy „Click Me” feliratú ActiveX parancsgombot tartalmaz.

## Előkövetelmények

- Java 17 vagy újabb telepítve
- Maven vagy Gradle a függőségkezeléshez
- Aspose.Words for Java licenc (vagy a kiértékelő verzió)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Alapvető Java programozási ismeretek

> **Pro tipp:** Amikor először futtatod a példát, az Aspose.Words egy ideiglenes licencfájlt ír. Tartsd a fájlt a lefordított JAR mellé, hogy elkerüld a kiértékelési figyelmeztetéseket.

## Üres Word dokumentum létrehozása Aspose.Words-szal

Az első lépés egy `Document` objektum példányosítása. Egy üres `Document` egy vadonúj Word fájlt képvisel, amely nem tartalmaz bekezdéseket, táblázatokat vagy más elemeket.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` egy folyékony API-t biztosít a tartalom hozzáadásához, vezérlők beszúrásához és a dokumentumfa navigálásához. Ebben a pontban a fájl még memóriában van; semmi sem lett lemezre írva.

## Hogyan illessz be ActiveX gombot a Word dokumentumba

Az Aspose.Words a `Forms2OleControl` osztályt teszi elérhetővé a régi ActiveX vezérlőkkel való munkához. A következő hívás egy **CommandButton** vezérlőt hoz létre, és a kurzort az beszúrási pontba helyezi.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Az `insertForms2OleControl` metódus egy kezelőt ad vissza, amelyet a dokumentum mentése előtt konfigurálhatsz. Ez a **hogyan illessz be activex gombot** a Word fájlba Java használatával magja.

## Hogyan állítsd be a gomb méreteit

Egy túl kicsi vagy rosszul elhelyezett gomb amatőrnek tűnik. A vezérlő tulajdonságain keresztül állíthatod a szélességét, magasságát és koordinátáit.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Ezek a négy sor megbízhatóan megválaszolják, **hogyan állítsd be a gomb méreteit**. Az értékek pontban vannak megadva (1 pt = 1/72 hüvelyk), ami megegyezik a Word belső mérési rendszerével.

## A gomb feliratának beállítása

A gombon megjelenő szöveget a `Caption` tulajdonság szabályozza. Egy egyértelmű felirat beállítása javítja a használhatóságot.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

A `"Click Me"` szöveget bármilyen, az alkalmazásodnak megfelelő karakterláncra cserélheted, például `"Submit"` vagy `"Generate Report"`.

## A Word fájl mentése és ellenőrzése

Végül mentsd a dokumentumot lemezre. A fájl tartalmazni fogja az üres oldalt és az újonnan beszúrt ActiveX gombot.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

A program futtatása után nyisd meg a `output/CommandButton.docx` fájlt a Microsoft Wordben. Egyetlen oldalt kell látnod, amelyen a megadott koordinátákon elhelyezkedő gomb szerepel. A gomb megnyomása a Wordben az alapértelmezett ActiveX viselkedést indítja el (ami általában semmit sem csinál, hacsak nem csatolsz makrót).

### Várható kimenet

- `CommandButton.docx` nevű fájl az `output` mappában.
- A dokumentum egy üres oldalt tartalmaz.
- Egy ActiveX **CommandButton** jelenik meg a (100 pt, 150 pt) koordinátán, 120 pt × 30 pt mérettel és a „Click Me” felirattal.

## Teljes, futtatható példa

Az alábbiakban a teljes forrásfájl található, amelyet bemásolhatsz a fejlesztői környezetedbe. Minden szükséges import benne van, és a kód követi a fent leírt lépésről‑lépésre struktúrát.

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

## Gyakori kérdések és szélhelyzetek

| Kérdés | Válasz |
|----------|--------|
| **Működni fog a gomb minden Word verzióban?** | A CommandButton egy régi ActiveX vezérlő, amelyet a Windowsra készült asztali Word verziók támogatnak. Nem jelenik meg a macOS- vagy a Word Online verziókban. |
| **Programozottan hozzáadhatok kattintás‑kezelő makrót?** | Az Aspose.Words nem ágyaz be VBA kódot. Makrót kézzel vagy a Word objektummodellen keresztül kell hozzáadni a dokumentum generálása után. |
| **Mi van, ha másik vezérlő típusra van szükségem?** | Cseréld le a `Forms2OleControlType.COMMAND_BUTTON` értéket bármely más enum értékre, például `CHECK_BOX` vagy `OPTION_BUTTON`. |
| **Hogyan változtassam meg a gomb betűtípusát vagy színét?** | Használd a `setFontName`, `setFontSize` és `setForeColor` metódusokat a `Forms2OleControl` objektumon. |
| **Van mód a gombot meglévő dokumentumba beszúrni?** | Töltsd be a meglévő fájlt a `new Document("Existing.docx")` segítségével, majd kövesd ugyanazokat a beszúrási lépéseket. |

## Következő lépések

- Fedezd fel a **create word document java** technikákat táblázatok, képek és formázott szöveg hozzáadásához.
- Kombináld a gombot egy VBA makróval, hogy egyedi műveleteket hajtson végre a felhasználó kattintásakor.
- Használd az Aspose.Words levélösszevonási (mail‑merge) funkcióját személyre szabott levelek generálásához, amelyek ActiveX vezérlőket tartalmaznak.
- Keresztplatformos megoldásokhoz fontold meg a Content Controls (`StructuredDocumentTag`) használatát az ActiveX helyett, amelyek a Word webes változatában is támogatottak.

---

A tutorial követésével most már tudod, hogyan **hozz létre egy üres Word dokumentumot**, **illessz be egy ActiveX parancsgombot**, és **állítsd be a gomb méreteit** Java használatával. A megközelítés bármelyik újabb JDK-val működik, és teljes programozott irányítást biztosít a Word fájlok felett, lehetővé téve az automatizált dokumentumgenerálást jelentések, űrlapok és interaktív sablonok számára.

## Mi legyen a következő tanulnivalód?

Az alábbi tutorialok szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy elsajátíthasd a további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [Üres Word dokumentum létrehozása és ActiveX gomb hozzáadása (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Hogyan illessz be parancsgombot egy Word dokumentumba Java használatával](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Hogyan hozz létre üres Word dokumentumot Aspose.Words for Java-val](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}