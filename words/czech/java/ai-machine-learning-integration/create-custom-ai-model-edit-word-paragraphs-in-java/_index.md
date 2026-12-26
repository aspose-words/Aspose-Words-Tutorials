---
category: general
date: 2026-12-22
description: Zjistěte, jak vytvořit vlastní AI model v jazyce Java s Aspose.Words,
  integrovat lokální LLM a upravit odstavce Word tak, aby byl text formálnější nebo
  nahradit text odstavce.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Zjistěte, jak vytvořit vlastní AI model v jazyce Java s Aspose.Words,
  integrovat lokální LLM a upravit odstavce Word tak, aby byl text formálnější nebo
  nahradit text odstavce.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Vytvořte vlastní AI model pro úpravu odstavců Word v jazyce Java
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
title: Vytvořte vlastní AI model pro úpravu odstavců Word v jazyce Java
url: /cs/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte vlastní AI model – úprava odstavců Wordu v Javě

Už jste někdy potřebovali **vytvořit vlastní AI model**, který vylepší odstavec v souboru Word? Možná máte hromadu smluv, které znějí příliš neformálně, a chtěli byste text učinit formálnějším jedním řádkem kódu. Dobrá zpráva je, že to můžete udělat přesně tak – bez externích služeb, bez těžkopádných SDK, jen s Aspose.Words pro Java a kompatibilním OpenAI endpointem.

V tomto tutoriálu projdeme každý krok potřebný k **vytvoření vlastního AI modelu**, připojení k lokálnímu LLM serveru a následnému *nahrazení textu odstavce* formálnějším zněním. Na konci budete mít spustitelný Java program, který **upravit odstavec pomocí AI**, přepíše odstavec ve Wordu a uloží výsledek zpět na disk. Žádné zbytečnosti, jen praktické řešení, které můžete zkopírovat‑vložit do svého projektu.

> **Co budete potřebovat**  
> • Java 17 nebo novější (kód se kompiluje i s dřívějšími verzemi, ale 17 je optimální)  
> • Aspose.Words pro Java 23.9 (nebo nejnovější vydání)  
> • Běžící OpenAI‑kompatibilní LLM server (např. Ollama, LocalAI) naslouchající na `http://localhost:8000/v1`  
> • Vstupní Word dokument (`input.docx`) umístěný ve složce, ke které máte přístup  

Pokud se ptáte, *proč stavět vlastní model* místo přímého volání OpenAI, odpověď je flexibilita: řídíte endpoint, můžete měnit modely bez úprav kódu a držíte API klíče mimo zdrojový repozitář. Pojďme na to.

## Rychlé odpovědi
- **Mohu použít lokální LLM?** Ano, stačí nasměrovat `AiModelEndpoint` na `http://localhost:8000/v1`.  
- **Potřebuji internetové připojení?** Ne, lokální server funguje offline po svém spuštění.  
- **Jaká verze Aspose.Words je vyžadována?** Verze 23.9 nebo novější.  
- **Zůstane formátování zachováno?** Styl odstavce zůstane nedotčen, protože nahrazujeme jen textové běhy.  
- **Jak dlouho trvá demo?** Méně než minutu pro typický 200‑slovný odstavec na moderním notebooku.

## Co je „vytvořit vlastní AI model“?
`create custom AI model` označuje konfiguraci Aspose.Words k volání externího, OpenAI‑kompatibilního jazykového modelu, který hostujete sami. To vám umožní provádět AI‑řízené úpravy bez odesílání dat třetí straně, což poskytuje plnou kontrolu nad soukromím, latencí a verzováním modelu při zachování jednoduché integrace.

## Proč použít lokální LLM pro úpravu odstavců ve Wordu?
Lokální LLM vám dává plnou kontrolu nad soukromím dat, latencí a verzováním modelu. Aspose.Words může komunikovat s libovolným endpointem, který dodržuje OpenAI chat schéma, takže můžete přepnout z Ollama na Azure OpenAI pouhou změnou URL a API klíče.

## Vytvořte vlastní AI model – nastavení a konfigurace

Nejprve musíme Aspose.Words říct, kde náš LLM sídlí. Třída `AiModelEndpoint` uchovává URL a volitelný API klíč. Protože používáme lokální server, klíč může být prázdný řetězec, ale parametr je povinný.

**Přímá odpověď:** Definujte `AiModelEndpoint` s URL lokálního serveru a prázdným API klíčem; tento objekt říká Aspose.Words, kam posílat všechny AI požadavky.

`AiModelEndpoint` je jednoduchý kontejner, který ukládá adresu endpointu a autentizační token pro AI službu.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Tip:** Pokud někdy přejdete na hostovaný model (např. Azure OpenAI), stačí změnit URL a klíč – žádné další úpravy kódu nejsou potřeba.

## Načtení Word dokumentu

Nyní načteme zdrojový soubor do paměti. `Document` umí číst `.docx`, `.doc`, `.rtf` a mnoho dalších formátů, ale v tomto příkladu zůstáváme u `.docx`.

**Přímá odpověď:** Vytvořte objekt `Document` s cestou k `input.docx`; Aspose.Words načte soubor do manipulovatelného objektového modelu.

`Document` je vrcholový objekt Aspose.Words, který představuje jeden Word soubor v paměti.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Ujistěte se, že `YOUR_DIRECTORY` ukazuje na skutečnou složku; jinak narazíte na `FileNotFoundException`. Ve skutečné aplikaci můžete cestu předat jako argument příkazové řádky nebo ji načíst z konfiguračního souboru.

## Inicializace vlastního AI modelu

Vytvoříme `AiModel` typu `CUSTOM` a přiřadíme mu endpoint, který jsme definovali dříve. Tím říkáme Aspose.Words, aby všechny AI volání směroval přes náš vlastní server.

**Přímá odpověď:** Sestavte `AiModel` s `AiModelType.CUSTOM` a dříve vytvořeným `AiModelEndpoint`; Aspose.Words použije tento model pro každý `editText` volání.

`AiModel` zapouzdřuje typ modelu, endpoint a volitelný název modelu, což umožňuje Aspose.Words generovat správný JSON payload pro LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` představuje konfiguraci AI modelu, kterou Aspose.Words používá při komunikaci s jazykovou službou.

## Získání a přepsání prvního odstavce

Zde skutečně **učiníme text formálnějším**. Načteme první odstavec, pošleme jeho surový text modelu s výzvou a získáme upravenou verzi.

**Přímá odpověď:** Zavolejte `editText` na text prvního odstavce s výzvou „Make it more formal“; metoda vrátí upravený řetězec z LLM.

`editText` posílá JSON payload jako `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` na nakonfigurovaný endpoint a vrací odpověď modelu.  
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

`editText` odesílá text odstavce AI modelu a vrací revidovaný obsah jako prostý řetězec.

> **Proč to funguje:** LLM vidí původní odstavec a instrukci, poté odpoví upraveným textem.

## Nahrazení původního obsahu odstavce

Nyní **nahrazujeme text odstavce** uvnitř objektového modelu Wordu. Vymažeme všechny existující běhy (`Run`) a vložíme nový `Run` obsahující AI‑generovaný řetězec.

**Přímá odpověď:** Odstraňte všechny existující objekty `Run` z odstavce a přidejte nový `Run`, který obsahuje AI‑generovaný text, přičemž zachováte styl odstavce.

`Run` představuje souvislý úsek znaků se stejným formátováním. Vytvořením nového `Run` uvnitř existujícího `Paragraph` zachováte původní styl a vyměníte jen text.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` je segment textu s jednotným formátováním v rámci odstavce.

Dejte pozor, abyste nevolali `firstParagraph.setText()` – tato metoda by odstranila veškeré formátování. Použití `Run` zachovává styl odstavce (nadpis, odrážka atd.) při výměně znaků.

## Uložení upraveného dokumentu

Nakonec zapíšeme modifikovaný dokument zpět na disk. Můžete přepsat původní soubor nebo, jak děláme zde, vytvořit novou kopii.

**Přímá odpověď:** Zavolejte `document.save("output.docx")` pro zápis změn; Aspose.Words automaticky provede všechny konverze formátů.

`Document.save` určuje výstupní formát podle přípony souboru, takže předáním „output.docx“ vytvoří Word soubor.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` zapisuje dokument z paměti do souboru ve zvoleném formátu.

Po otevření `output.docx` byste měli vidět, že první odstavec nyní zní podstatně formálněji. Pokud LLM neprovedl instrukci dokonale, můžete výzvu upravit nebo zkusit jinou verzi modelu.

## Kompletní funkční příklad

Níže je celý program – zkopírujte jej do `LlmDemo.java`, upravte cesty a spusťte pomocí `javac` + `java`.

**Přímá odpověď:** Kompletní příklad spojuje konfiguraci endpointu, načtení dokumentu, inicializaci AI modelu, úpravu textu a uložení – vše v jedné metodě `main`.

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

**Očekávaný výstup:** Otevřete `output.docx` a uvidíte, že původní odstavec byl transformován. Například neformální věta „We’ll get the thing done soon.“ může být převedena na „We shall complete the task promptly.“ Přesná formulace závisí na použitém modelu.

## Často kladené otázky a okrajové případy

### Co když má můj dokument více sekcí?

Výše uvedený kód upravuje jen *první* odstavec *první* sekce. Pro **edit paragraph with AI** v celém souboru projděte `document.getSections()` a poté každou `section.getBody().getParagraphs()`. Nezapomeňte přeskočit prázdné odstavce, jinak LLM dostane prázdný řetězec a nevrátí nic.

### Jak zacházet s dlouhými odstavci, které překračují limit tokenů?

Většina LLM má limit vstupu kolem 4 000 tokenů. Pokud je odstavec neobvykle dlouhý, rozdělte jej na menší úseky před voláním `editText`. Stejnou instanci `AiModel` můžete použít opakovaně; jen dbejte na limity rychlosti vašeho lokálního serveru. Rozdělení zajistí, že každá žádost zůstane v okně tokenů modelu a vyhnete se chybám oříznutí.

### Můžu použít jinou instrukci, např. „shrň“ nebo „přelož do francouzštiny“?

Určitě. Druhý argument `editText` je volný text. Pro shrnutí můžete předat `"Summarize in one sentence"`. Pro překlad `"Translate to French, keep the tone formal"` funguje stejně. Tato flexibilita vám umožní **replace paragraph text** v mnoha scénářích bez změny kódu.

### Co když můj LLM server vyžaduje HTTPS s vlastním certifikátem?

`AiModelEndpoint` přijímá URL s `https://`. Pokud certifikát není důvěryhodný, musíte nakonfigurovat SSL kontext Javy, aby jej akceptoval, nebo spustit server s platným certifikátem. Toto nastavení přesahuje rozsah tohoto tutoriálu, ale je dobře zdokumentováno v Java SSL návodech.

## Tipy pro produkčně připravenou integraci

| Tip | Proč je důležitý |
|-----|-------------------|
| **Cache endpoint** | Opakované vytváření `AiModelEndpoint` při každém požadavku zvyšuje režii. |
| **Dávkové úpravy** | Pokud máte mnoho odstavců, pošlete je v jedné žádosti (např. jako JSON pole) a snížíte latenci. |
| **Validace výstupu LLM** | Vždy zkontrolujte, zda vrácený řetězec není null nebo prázdný, než jej vložíte. |
| **Logování výzev a odpovědí** | Užitečné pro ladění a pro soulad, když přepisujete právní text. |
| **Graceful fallback** | Pokud je LLM nedostupný, vraťte původní odstavec nebo použijte jednoduchou heuristiku přepisu. |

## Často kladené otázky

**Q: Můžu použít tento přístup s cloudovým LLM jako Azure OpenAI?**  
Ano. Nahraďte URL endpointu Azure OpenAI endpointem a zadejte Azure API klíč v `AiModelEndpoint`. Zbytek kódu – inicializace modelu, volání `editText` a manipulace s dokumentem – zůstane beze změny, takže můžete přepínat mezi lokálními a cloudovými službami s minimálním úsilím.

**Q: Je pro produkční nasazení potřeba komerční licence pro Aspose.Words?**  
Ano, pro produkční nasazení je vyžadována platná licence Aspose.Words; bez ní se zobrazí vodotisk a funkčnost bude omezená. Pro vývoj a testování můžete použít bezplatnou evaluační licenci, která poskytuje plný přístup po omezenou dobu.

**Q: Jak se výkon mění u velkých dokumentů?**  
Protože upravujeme jeden odstavec po druhém a dokument načteme jen jednou, paměťová náročnost zůstává nízká i u souborů o 500 stránkách. Dominantním faktorem je latence jednotlivých LLM požadavků, takže dávkové zpracování nebo rychlejší lokální model může výrazně zvýšit celkovou propustnost.

**Q: Co když LLM vrátí značkování nebo HTML?**  
Metoda `editText` vrací prostý text. Pokud je váš model nastaven na výstup HTML, budete muset značky odstranit (např. pomocí Jsoup) před vložením řetězce do `Run`. Tím zajistíte, že Word dokument zůstane čistý a bez nechtěného značkování.

**Q: Mohu cílit i na jiné formáty, např. PDF?**  
Ano. Aspose.Words dokáže načíst PDF jako dokument, ale přímá úprava PDF textu je omezená; nejlepší výsledek získáte konverzí do DOCX, úpravou a následným uložením zpět do PDF pomocí `document.save("output.pdf")`.

## Závěr

Ukázali jsme vám, jak **vytvořit vlastní AI model** s Aspose.Words, připojit jej k OpenAI‑kompatibilnímu endpointu a následně **edit paragraph with AI** pro **zvýšení formálnosti** textu. Dodržením šesti kroků – definice endpointu, načtení dokumentu, inicializace modelu, získání a přepsání odstavce, nahrazení původního obsahu a uložení souboru – máte nyní opakovatelný vzor pro AI‑řízené zpracování Wordu v Javě. Rozšiřte tento vzor na dávkové zpracování, vícejazyčný překlad nebo automatizovanou revizi smluv a odemkněte silnou automatizaci dokumentů, aniž byste opustili svůj Java kód.

---

**Poslední aktualizace:** 2026-12-22  
**Testováno s:** Aspose.Words pro Java 23.9  
**Autor:** Aspose

## Související tutoriály

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}