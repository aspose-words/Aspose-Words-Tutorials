---
category: general
date: 2026-12-22
description: Ismerje meg, hogyan hozhat létre egyedi AI modellt Java-ban az Aspose.Words
  segítségével, integráljon egy helyi LLM-et, és szerkessze a Word bekezdéseket, hogy
  a szöveget formálisabbá tegye vagy cserélje a bekezdés szövegét.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Ismerje meg, hogyan hozhat létre egyedi AI modellt Java-ban az Aspose.Words
  segítségével, integráljon egy helyi LLM-et, és szerkessze a Word bekezdéseket, hogy
  a szöveget formálisabbá tegye vagy cserélje a bekezdés szövegét.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Egyedi AI modell létrehozása a Word bekezdések szerkesztéséhez Java-ban
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
    a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
    text.
  headline: Create custom AI model to edit Word paragraphs in Java
  type: TechArticle
- questions:
  - answer: Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.
    question: Can I use a local LLM?
  - answer: No, a local server works offline after it’s started.
    question: Do I need an internet connection?
  - answer: Version 23.9 or newer.
    question: Which Aspose.Words version is required?
  - answer: The paragraph style stays intact because we replace only the text runs.
    question: Will formatting be preserved?
  - answer: Under a minute for a typical 200‑word paragraph on a modern laptop.
    question: How long does the demo take?
  type: FAQPage
tags:
- custom AI model
- Aspose.Words
- Java AI integration
- Word paragraph editing
title: Egyedi AI modell létrehozása a Word bekezdések szerkesztéséhez Java-ban
url: /hu/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Egyedi AI modell létrehozása – Word bekezdések szerkesztése Java-ban

Valaha is szükséged volt **create custom AI model**-ra, amely egy bekezdést csiszol egy Word fájlban? Lehet, hogy van egy csomag szerződés, amelyek túl laza hangvételűek, és egyetlen kódsorral formálisabbá szeretnéd tenni a szöveget. A jó hír, hogy pontosan ezt megteheted – külső szolgáltatás nélkül, nehéz SDK-k nélkül, csak az Aspose.Words for Java és egy OpenAI‑kompatibilis végpont segítségével.

Ebben az oktatóanyagban lépésről lépésre végigvezetünk minden szükséges lépésen a **create custom AI model** létrehozásához, egy helyi LLM szerverhez való csatlakoztatásához, majd a *replace paragraph text* formálisabb változattal való helyettesítéséhez. A végére egy futtatható Java programod lesz, amely **edit paragraph with AI**, átír egy Word bekezdést, és az eredményt visszaírja a lemezre. Nincs felesleges szöveg, csak egy gyakorlati megoldás, amelyet egyszerűen beilleszthetsz a saját projektedbe.

> **What you’ll need**  
> • Java 17 vagy újabb (a kód korábbi verziókkal is lefordítható, de a 17 a legoptimálisabb)  
> • Aspose.Words for Java 23.9 (vagy a legújabb kiadás)  
> • Egy futó OpenAI‑kompatibilis LLM szerver (pl. Ollama, LocalAI) a `http://localhost:8000/v1` címen  
> • Egy bemeneti Word dokumentum (`input.docx`) egy általad irányított mappában  

Ha azon tűnődsz, *miért érdemes egyedi modellt építeni* az OpenAI közvetlen hívása helyett, a válasz a rugalmasság: te irányítod a végpontot, modellcserét kódváltoztatás nélkül végezhetsz, és az API kulcsokat a forráskódból távol tarthatod. Merüljünk el.

## Gyors válaszok
- **Használhatok helyi LLM-et?** Igen, csak állítsd be a `AiModelEndpoint`-ot a `http://localhost:8000/v1` címre.  
- **Szükség van internetkapcsolatra?** Nem, a helyi szerver offline is működik, miután elindult.  
- **Melyik Aspose.Words verzió szükséges?** 23.9 vagy újabb verzió.  
- **Megmarad a formázás?** A bekezdés stílusa érintetlen marad, mivel csak a szöveg‑run‑okat cseréljük.  
- **Mennyi időt vesz igénybe a demo?** Egy tipikus 200 szavas bekezdés kevesebb, mint egy perc egy modern laptopon.

## Mi az a create custom AI model?
`create custom AI model` arra utal, hogy az Aspose.Words‑t úgy konfiguráljuk, hogy egy külső, OpenAI‑kompatibilis nyelvi modellt hívjon meg, amelyet saját magunk üzemeltetünk. Ez lehetővé teszi az AI‑vezérelt szerkesztéseket anélkül, hogy adatokat küldenénk egy harmadik fél felhőszolgáltatásába, teljes adatvédelmi, késleltetési és verziókezelési kontrollt biztosítva, miközben az integráció egyszerű marad.

## Miért használjunk helyi LLM-et Word bekezdések szerkesztéséhez?
A helyi LLM teljes adatvédelmi, késleltetési és verziókezelési kontrollt nyújt. Az Aspose.Words bármely, az OpenAI chat séma szerint működő végponttal tud kommunikálni, így egy URL és egy API kulcs módosításával átválthatunk például Ollamáról Azure OpenAI‑ra.

## Egyedi AI modell létrehozása – beállítás és konfiguráció

Először meg kell mondanunk az Aspose.Words‑nek, hol található a LLM. Az `AiModelEndpoint` osztály tárolja az URL‑t és az opcionális API kulcsot. Mivel helyi szervert használunk, a kulcs lehet üres string, de a paraméter kötelező.

**Direct answer:** Definiálj egy `AiModelEndpoint`‑ot a helyi szerver URL‑jével és egy üres API kulccsal; ez az objektum megmondja az Aspose.Words‑nek, hová küldje az összes AI kérést.

```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** Ha valaha egy felhőalapú modellre (pl. Azure OpenAI) váltasz, csak a URL‑t és a kulcsot módosítsd – egyéb kódbeli változtatásra nincs szükség.

## Word dokumentum betöltése

Most betöltjük a forrásfájlt a memóriába. A `Document` képes `.docx`, `.doc`, `.rtf` és sok más formátum olvasására, de ebben a példában a `.docx`-re korlátozódunk.

**Direct answer:** Hozz létre egy `Document` objektumot az `input.docx` elérési úttal; az Aspose.Words betölti a fájlt egy manipulálható objektummodellbe.

`Document` az Aspose.Words legfelső szintű objektuma, amely egyetlen Word fájlt reprezentál a memóriában.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Győződj meg róla, hogy a `YOUR_DIRECTORY` egy valódi mappára mutat; ellenkező esetben `FileNotFoundException`-t kapsz. Valós alkalmazásban a útvonalat parancssori argumentumként vagy konfigurációs fájlból is beolvashatod.

## Egyedi AI modell inicializálása

Létrehozunk egy `AiModel`‑t `CUSTOM` típusúként, és megadjuk a korábban definiált végpontot. Ez azt mondja az Aspose.Words‑nek, hogy minden AI hívást a saját szerverünkön keresztül irányítson.

**Direct answer:** Építs egy `AiModel`‑t `AiModelType.CUSTOM`‑del és a korábban létrehozott `AiModelEndpoint`‑tal; az Aspose.Words ezt a modellt fogja használni minden `editText` hívásnál.

`AiModel` tartalmazza a modell típusát, a végpontot és egy opcionális modellnevet, lehetővé téve, hogy az Aspose.Words a megfelelő JSON payload‑ot generálja a LLM számára.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` az AI modell konfigurációját reprezentálja, amelyet az Aspose.Words a nyelvi szolgáltatással való kommunikáció során használ.

## Az első bekezdés lekérése és átírása

Itt történik a **szöveg formálisabbá tétele**. Kivesszük az első bekezdést, a nyers szöveget elküldjük a modellnek egy prompttal, és megkapjuk a szerkesztett változatot.

**Direct answer:** Hívd meg az `editText`‑et az első bekezdés szövegén a „Make it more formal” prompttal; a metódus visszaadja a LLM‑től kapott módosított karakterláncot.

`editText` egy JSON payload‑ot küld, például `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` a konfigurált végpontra, és visszaadja a modell válaszát.  
```java
        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");
```

`editText` elküldi a bekezdés szövegét az AI modellnek, és a módosított tartalmat egyszerű szövegként adja vissza.

> **Why this works:** A LLM látja az eredeti bekezdést és az instrukciót, majd a módosított szöveggel válaszol.

## Az eredeti bekezdés tartalmának cseréje

Most **replace paragraph text**-et hajtunk végre a Word objektummodellben. Töröljük az összes meglévő run‑t (a szöveg alacsony szintű darabjait), és egy új `Run`‑t illesztünk be, amely az AI‑generált szöveget tartalmazza.

**Direct answer:** Távolítsd el az összes meglévő `Run` objektumot a bekezdésből, majd adj hozzá egy új `Run`‑t, amely az AI‑generált szöveget tartalmazza, megőrizve a bekezdés stílusát.

`Run` egy összefüggő karaktercsoportot képvisel azonos formázással. Új `Run` létrehozásával a meglévő `Paragraph`‑on belül megőrzöd az eredeti stílust, miközben a szöveget cseréled.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` egy szövegszegmens, amely egységes formázással rendelkezik egy bekezdésen belül.

Légy óvatos, hogy ne hívd meg a `firstParagraph.setText()`‑t – ez a metódus eltávolítaná a formázást. A `Run` használata megőrzi a bekezdés stílusát (cím, lista, stb.) a karakterek cseréje közben.

## A szerkesztett dokumentum mentése

Végül visszaírjuk a módosított dokumentumot a lemezre. Felülírhatod az eredeti fájlt, vagy – ahogy itt tesszük – létrehozhatsz egy új másolatot.

**Direct answer:** Hívd meg a `document.save("output.docx")`‑t a változtatások írásához; az Aspose.Words automatikusan kezeli a formátumkonverziókat.

`Document.save` a fájlkiterjesztés alapján határozza meg a kimeneti formátumot, így a “output.docx” megadása egy Word fájlt ír ki.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` a memóriában lévő dokumentumot a megadott formátumú fájlba írja.

Amikor megnyitod az `output.docx`‑et, az első bekezdés már jelentősen formálisabb hangvételű lesz. Ha a LLM nem követte pontosan az instrukciót, finomíthatod a promptot vagy másik modellverziót próbálhatsz.

## Teljes működő példa

Az alábbiakban a teljes program látható – másold be a `LlmDemo.java`‑ba, állítsd be az útvonalakat, majd futtasd `javac` + `java` parancsokkal.

**Direct answer:** A teljes példa összekapcsolja a végpont konfigurációt, a dokumentum betöltését, az AI modell inicializálását, a szöveg szerkesztését és a mentést – mindezt egyetlen `main` metódusban.

```java
import com.aspose.words.*;
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required

        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");

        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);

        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");

        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));

        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

**Expected output:** Nyisd meg az `output.docx`‑et, és láthatod, hogy az eredeti bekezdés átalakult. Például egy laza mondat, mint „We’ll get the thing done soon.” így nézhet ki: „We shall complete the task promptly.” A pontos megfogalmazás a használt modelltől függ.

## Gyakori kérdések és szélhelyzetek

### Mi van, ha a dokumentumnak több szekciója van?

A fenti kód csak az *első* bekezdést az *első* szekcióból módosítja. A **edit paragraph with AI** minden bekezdésre való alkalmazásához iterálj a `document.getSections()`-en, majd minden `section.getBody().getParagraphs()` elemen. Ne felejtsd el kihagyni az üres bekezdéseket, különben a LLM egy üres stringet kap és semmit sem ad vissza.

### Hogyan kezeljem a nagyon hosszú bekezdéseket, amelyek meghaladják a tokenkorlátot?

A legtöbb LLM körülbelül 4 000 tokenra korlátozza a bemenetet. Ha egy bekezdés szokatlanul hosszú, oszd fel kisebb darabokra, mielőtt meghívod az `editText`‑et. Az `AiModel` példány újrahasználható; csak ügyelj a helyi szervered rate limitjeire. A felosztás biztosítja, hogy minden kérés a modell tokenablakán belül marad, és elkerülöd a csonkítási hibákat.

### Használhatok más instrukciót, például „összefoglalás” vagy „fordítás franciára”?

Természetesen. Az `editText` második argumentuma szabad szöveg. Összefoglaláshoz például add meg a `"Summarize in one sentence"` promptot. Fordításhoz a `"Translate to French, keep the tone formal"` is működik. Ez a rugalmasság lehetővé teszi, hogy **replace paragraph text**-et számos szcenárióban alkalmazz kómmódosítás nélkül.

### Mi van, ha az LLM szerverem HTTPS‑t igényel önaláírt tanúsítvánnyal?

Az `AiModelEndpoint` elfogadja a `https://`‑vel kezdődő URL‑t. Ha a tanúsítvány nem megbízható, konfigurálnod kell a Java SSL kontextusát, hogy elfogadja, vagy érvényes tanúsítvánnyal indítsd a szervert. Ez a beállítás kívül esik az oktatóanyag keretein, de a Java SSL útmutatókban részletesen le van dokumentálva.

## Tippek a termelés‑kész integrációhoz

| Tipp | Miért fontos |
|-----|----------------|
| **Cache the endpoint** | Az `AiModelEndpoint` minden kérésnél történő újra‑létrehozása felesleges terhet jelent. |
| **Batch edits** | Sok bekezdés esetén egyetlen kérésben (pl. JSON tömb) küldve csökkentheted a késleltetést. |
| **Validate LLM output** | Mindig ellenőrizd, hogy a visszakapott string nem null vagy üres, mielőtt beillesztenéd. |
| **Log prompts and responses** | Hasznos hibakereséshez és megfelelőséghez, ha jogi szövegeket írsz át. |
| **Graceful fallback** | Ha az LLM nem elérhető, térj vissza az eredeti bekezdéshez vagy egy egyszerű heuristikus átíráshoz. |

## Gyakran feltett kérdések

**Q: Használhatom ezt a megközelítést felhő‑alapú LLM‑mel, például Azure OpenAI‑val?**  
Igen. Cseréld le a végpont URL‑t az Azure OpenAI URL‑re, és add meg az Azure API kulcsot az `AiModelEndpoint`‑ban. A kód többi része – a modell inicializálása, az `editText` hívások és a dokumentumkezelés – változatlan marad, így könnyedén válthatsz helyi és felhőszolgáltatás között.

**Q: Szükséges kereskedelmi licenc az Aspose.Words‑hez?**  
Érvényes Aspose.Words licenc szükséges a termelési környezetben; licenc nélkül értékelő vízjelek és korlátozott funkcionalitás jelenik meg. Fejlesztéshez és teszteléshez használható a ingyenes értékelő licenc, amely korlátozott időre teljes funkcionalitást biztosít.

**Q: Hogyan skálázódik a teljesítmény nagy dokumentumok esetén?**  
Mivel egy bekezdést egyszerre szerkeszünk, és a dokumentumot csak egyszer töltjük be, a memóriahasználat alacsony marad még 500 oldalas fájloknál is. A fő tényező az egyes LLM kérések késleltetése, ezért a batch‑feldolgozás vagy egy gyorsabb helyi modell jelentősen javíthatja a teljes átfutási időt.

**Q: Mit tegyek, ha a LLM HTML‑t vagy egyéb markup‑ot ad vissza?**  
Az `editText` metódus egyszerű szöveget ad vissza. Ha a modell HTML‑t generál, a szöveget előbb tisztítsd meg (pl. Jsoup‑pal), mielőtt a `Run`‑ba illeszted. Így a Word dokumentum tiszta marad, és nem tartalmaz nem kívánt markup‑ot.

**Q: Célzhatok más fájlformátumokat, például PDF‑et?**  
Igen. Az Aspose.Words képes PDF‑t betölteni dokumentumként, de a PDF szöveg közvetlen szerkesztése korlátozott; a legjobb eredmény érdekében először DOCX‑re konvertáld. Szerkesztés után a dokumentumot vissza mentheted PDF‑ként a `document.save("output.pdf")` hívással.

## Következtetés

Megmutattuk, hogyan **create custom AI model**‑t építhetsz az Aspose.Words‑szal, hogyan csatlakoztathatod egy OpenAI‑kompatibilis végponthoz, és hogyan **edit paragraph with AI**‑val **make text more formal**. A hat lépés – végpont definiálása, dokumentum betöltése, modell inicializálása, bekezdés lekérése és átírása, eredeti tartalom cseréje, majd mentés – egy újrahasználható mintát ad az AI‑vezérelt Word feldolgozáshoz Java‑ban. Bővítheted ezt a mintát kötegelt feldolgozásra, többnyelvű fordításra vagy automatizált szerződés‑ellenőrzésre, és erőteljes dokumentum‑automatizálást érhetsz el anélkül, hogy elhagynád a Java kódodat.

---

**Last Updated:** 2026-12-22  
**Tested With:** Aspose.Words for Java 23.9  
**Author:** Aspose

## Kapcsolódó oktatóanyagok

- [Word dokumentum létrehozása Java-val egyedi LLM nyelvtani ellenőrzéssel](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [AI integrálása az Aspose.Words for Java API-val a DOCX és PDF dokumentumfeldolgozás automatizálásához – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words szövegfeldolgozás](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}