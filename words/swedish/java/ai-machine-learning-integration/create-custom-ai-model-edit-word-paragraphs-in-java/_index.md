---
category: general
date: 2026-12-22
description: Lär dig hur du skapar en anpassad AI-modell i Java med Aspose.Words,
  integrerar en lokal LLM och redigerar Word-paragrafer för att göra texten mer formell
  eller ersätta paragraftext.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Lär dig hur du skapar en anpassad AI-modell i Java med Aspose.Words,
  integrerar en lokal LLM och redigerar Word-paragrafer för att göra texten mer formell
  eller ersätta paragraftext.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Skapa en anpassad AI-modell för att redigera Word-paragrafer i Java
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
title: Skapa en anpassad AI-modell för att redigera Word-paragrafer i Java
url: /sv/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa anpassad AI-modell – redigera Word-paragrafer i Java

Har du någonsin behövt **create custom AI model** som kan förbättra ett stycke i en Word‑fil? Kanske har du en mängd kontrakt som alla låter lite för informella, och du skulle vilja göra texten mer formell med en enda kodrad. Den goda nyheten är att du kan göra exakt det—utan externa tjänster, utan tunga SDK:er, bara Aspose.Words för Java och en OpenAI‑compatible endpoint.

I den här handledningen går vi igenom varje steg som krävs för att **create custom AI model**, ansluta den till en lokal LLM‑server och sedan använda den för att *replace paragraph text* med en mer formell version. I slutet har du ett körbart Java‑program som **edit paragraph with AI**, skriver om ett Word‑stycke och sparar resultatet tillbaka till disk. Inga onödiga detaljer, bara en praktisk lösning som du kan kopiera‑klistra in i ditt eget projekt.

> **Vad du behöver**  
> • Java 17 eller nyare (koden kompilerar med tidigare versioner, men 17 är den optimala)  
> • Aspose.Words for Java 23.9 (eller den senaste versionen)  
> • En körande OpenAI‑compatible LLM‑server (t.ex. Ollama, LocalAI) som lyssnar på `http://localhost:8000/v1`  
> • Ett input‑Word‑dokument (`input.docx`) placerat i en mapp du kontrollerar  

Om du undrar *why bother building a custom model* istället för att anropa OpenAI direkt, så är svaret flexibilitet: du kontrollerar endpointen, du kan byta modeller utan kodändringar, och du håller eventuella API‑nycklar utanför ditt källkods‑repo. Låt oss dyka ner.

## Snabba svar
- **Kan jag använda en lokal LLM?** Ja, peka bara `AiModelEndpoint` på `http://localhost:8000/v1`.  
- **Behöver jag internetuppkoppling?** Nej, en lokal server fungerar offline efter att den har startats.  
- **Vilken Aspose.Words‑version krävs?** Version 23.9 eller nyare.  
- **Kommer formatering att bevaras?** Styckeformatet förblir intakt eftersom vi bara ersätter textkörningarna.  
- **Hur lång tid tar demonstrationen?** Under en minut för ett typiskt 200‑ord‑stycke på en modern laptop.

## Vad är create custom AI model?
`create custom AI model` avser att konfigurera Aspose.Words för att anropa en extern, OpenAI‑compatible språkmodell som du själv hostar. Detta låter dig köra AI‑drivna redigeringar utan att skicka data till en tredjeparts‑molntjänst, vilket ger dig full kontroll över integritet, latens och modellversionering samtidigt som integrationen hålls enkel.

## Varför använda en lokal LLM för att redigera Word‑paragrafer?
Att använda en lokal LLM ger dig full kontroll över dataintegritet, latens och modellversionering. Aspose.Words kan kommunicera med vilken endpoint som helst som följer OpenAI‑chat‑schemat, så du kan byta från Ollama till Azure OpenAI genom att bara ändra en URL och en API‑nyckel.

## Skapa anpassad AI-modell – installation och konfiguration

Först måste vi tala om för Aspose.Words var vår LLM finns. Klassen `AiModelEndpoint` innehåller URL:en och en valfri API‑nyckel. Eftersom vi använder en lokal server kan nyckeln vara en tom sträng, men parametern är obligatorisk.

**Direkt svar:** Definiera ett `AiModelEndpoint` med den lokala server‑URL:en och en tom API‑nyckel; detta objekt talar om för Aspose.Words var alla AI‑förfrågningar ska skickas.

`AiModelEndpoint` är en enkel behållare som lagrar endpoint‑adressen och autentiseringstoken för AI‑tjänsten.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** Om du någonsin byter till en hostad modell (t.ex. Azure OpenAI), ändra bara URL:en och nyckeln—inga andra kodändringar behövs.

## Ladda Word‑dokumentet

Nu läser vi in källfilen i minnet. `Document` kan läsa `.docx`, `.doc`, `.rtf` och många andra format, men för detta exempel håller vi oss till `.docx`.

**Direkt svar:** Instansiera ett `Document`‑objekt med sökvägen till `input.docx`; Aspose.Words laddar filen till en manipulerbar objektmodell.

`Document` är Aspose.Words översta objekt som representerar en enskild Word‑fil i minnet.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Se till att `YOUR_DIRECTORY` pekar på en riktig mapp; annars får du en `FileNotFoundException`. I en verklig applikation kan du skicka sökvägen som ett kommandoradsargument eller läsa den från en konfigurationsfil.

## Initiera den anpassade AI‑modellen

Vi skapar ett `AiModel` av typen `CUSTOM` och ger det den endpoint vi definierade tidigare. Detta talar om för Aspose.Words att routa alla AI‑anrop via vår egen server.

**Direkt svar:** Bygg ett `AiModel` med `AiModelType.CUSTOM` och det tidigare skapade `AiModelEndpoint`; Aspose.Words kommer att använda denna modell för varje `editText`‑anrop.

`AiModel` kapslar in modelltypen, endpointen och ett valfritt modellnamn, vilket möjliggör för Aspose.Words att generera rätt JSON‑payload för LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` representerar AI‑modellkonfigurationen som Aspose.Words använder när den kommunicerar med språk‑tjänsten.

## Hämta och skriv om det första stycket

Här är där vi faktiskt **make text more formal**. Vi hämtar det första stycket, skickar dess råa text till modellen med en prompt, och får den redigerade versionen.

**Direkt svar:** Anropa `editText` på det första styckets text med prompten “Make it more formal”; metoden returnerar den reviderade strängen från LLM.

`editText` skickar en JSON‑payload som `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` till den konfigurerade endpointen och returnerar modellens svar.  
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

`editText` skickar stycke‑texten till AI‑modellen och returnerar det reviderade innehållet som en vanlig sträng.

> **Varför detta fungerar:** LLM:n ser det ursprungliga stycket och instruktionen, och svarar sedan med den reviderade texten.

## Ersätt det ursprungliga styckeinnehållet

Nu **replace paragraph text** i Word‑objektmodellen. Vi rensar alla befintliga runs (de låg‑nivå textdelarna) och infogar ett nytt `Run` som innehåller den AI‑genererade strängen.

**Direkt svar:** Ta bort alla befintliga `Run`‑objekt från stycket, och lägg sedan till ett nytt `Run` som innehåller den AI‑genererade texten, vilket bevarar styckets stil.

`Run` representerar ett sammanhängande segment av tecken med samma formatering. Genom att skapa ett nytt `Run` i det befintliga `Paragraph` behåller du den ursprungliga stilen samtidigt som du byter ut texten.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` är ett segment av text med enhetlig formatering inom ett stycke.

Var försiktig så att du inte anropar `firstParagraph.setText()`—den metoden skulle ta bort all formatering. Att använda `Run` bevarar styckets stil (rubrik, punktlista, etc.) medan du byter ut de faktiska tecknen.

## Spara det redigerade dokumentet

Till sist skriver vi det modifierade dokumentet tillbaka till disk. Du kan skriva över originalfilen eller, som vi gör här, skapa en ny kopia.

**Direkt svar:** Anropa `document.save("output.docx")` för att skriva ändringarna; Aspose.Words hanterar alla formatkonverteringar automatiskt.

`Document.save` bestämmer utdataformatet från filändelsen, så att ange “output.docx” skriver en Word‑fil.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` skriver det i‑minnet‑dokumentet till en fil i det angivna formatet.

När du öppnar `output.docx` bör du se att det första stycket nu låter avsevärt mer formellt. Om LLM:n inte följde instruktionen perfekt kan du justera prompten eller prova en annan modellversion.

## Fullt fungerande exempel

Nedan är det kompletta programmet—kopiera det till `LlmDemo.java`, justera sökvägarna och kör det med `javac` + `java`.

**Direkt svar:** Det fullständiga exemplet knyter ihop endpoint‑konfiguration, dokumentladdning, AI‑modellinitiering, textredigering och sparande—allt i en enda `main`‑metod.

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

**Förväntat resultat:** Öppna `output.docx` och du kommer att se det ursprungliga stycket omvandlat. Till exempel kan en informell mening som “We’ll get the thing done soon.” bli “We shall complete the task promptly.” Den exakta formuleringen beror på modellen du använder.

## Vanliga frågor & edge cases

### Vad händer om mitt dokument har flera sektioner?

Koden ovan berör bara *första* stycket i *första* sektionen. För att **edit paragraph with AI** över hela filen, loopa igenom `document.getSections()` och sedan varje `section.getBody().getParagraphs()`. Kom ihåg att hoppa över tomma stycken, annars får LLM:n en tom sträng och returnerar inget.

### Hur hanterar jag stora stycken som överskrider token‑gränser?

De flesta LLM:er begränsar input till cirka 4 000 token. Om ett stycke är ovanligt långt, dela upp det i mindre delar innan du anropar `editText`. Du kan återanvända samma `AiModel`‑instans; var bara medveten om hastighetsgränser på din lokala server. Uppdelning säkerställer att varje begäran hålls inom modellens token‑fönster och undviker avkortningsfel.

### Kan jag använda en annan instruktion, som “summarize” eller “translate to French”?

Absolut. Det andra argumentet till `editText` är fritt formulerat. För en sammanfattning kan du skicka `"Summarize in one sentence"`. För översättning, `"Translate to French, keep the tone formal"` fungerar lika bra. Denna flexibilitet låter dig **replace paragraph text** för många scenarier utan att ändra någon kod.

### Vad händer om min LLM‑server kräver HTTPS med ett själv‑signerat certifikat?

`AiModelEndpoint` accepterar en URL med `https://`. Om certifikatet inte är betrott måste du konfigurera Javas SSL‑kontext för att lita på det, eller köra servern med ett giltigt certifikat. Den konfigurationen ligger utanför detta tutorials omfattning men är väl dokumenterad i Java SSL‑guiderna.

## Tips för produktionsklar integration

| Tip | Why it matters |
|-----|----------------|
| **Cache endpointen** | Att återskapa `AiModelEndpoint` vid varje begäran ger extra overhead. |
| **Batchredigeringar** | Om du har många stycken, skicka dem i en enda begäran (t.ex. JSON‑array) för att minska latensen. |
| **Validera LLM‑output** | Kontrollera alltid den returnerade strängen för null‑ eller tomma värden innan du infogar. |
| **Logga prompts och svar** | Användbart för felsökning och för efterlevnad när du skriver om juridisk text. |
| **Graceful fallback** | Om LLM:n är nere, falla tillbaka till originalstycket eller en enkel heuristisk omskrivning. |

## Vanliga frågor

**Q: Kan jag använda detta tillvägagångssätt med en molnhostad LLM som Azure OpenAI?**  
Ja. Byt ut endpoint‑URL:en mot Azure OpenAI‑endpointen och ange Azure‑API‑nyckeln i `AiModelEndpoint`. Resten av koden—inklusive modellinitiering, `editText`‑anrop och dokumenthantering—förblir oförändrad, så du kan växla mellan lokala och molntjänster med minimal ansträngning.

**Q: Krävs en kommersiell licens för Aspose.Words?**  
En giltig Aspose.Words‑licens krävs för produktionsdistributioner; utan den får du utvärderingsvattenstämplar och begränsad funktionalitet. För utveckling och testning kan du använda den kostnadsfria utvärderingslicensen, som ger full åtkomst till funktioner under en begränsad period.

**Q: Hur skalar prestandan med stora dokument?**  
Eftersom vi redigerar ett stycke i taget och bara laddar dokumentet en gång, förblir minnesanvändningen låg även för 500‑sidiga filer. Den dominerande faktorn är latensen för varje LLM‑begäran, så batch‑bearbetning eller en snabbare lokal modell kan avsevärt förbättra den totala genomströmningen.

**Q: Vad händer om LLM:n returnerar markup eller HTML?**  
`editText`‑metoden returnerar vanlig text. Om din modell är konfigurerad att outputa HTML måste du ta bort taggar (t.ex. med Jsoup) innan du infogar strängen i `Run`. Detta säkerställer att Word‑dokumentet förblir rent och fritt från oönskad markup.

**Q: Kan jag rikta in mig på andra filformat som PDF?**  
Ja. Aspose.Words kan ladda PDF som ett dokument, men direkt redigering av PDF‑text är begränsad; att konvertera till DOCX först ger bästa resultat. Efter redigering kan du spara dokumentet tillbaka till PDF med `document.save("output.pdf")`.

## Slutsats

Vi har visat dig hur du **create custom AI model** med Aspose.Words, ansluter den till en OpenAI‑compatible endpoint, och sedan **edit paragraph with AI** för att **make text more formal**. Genom att följa de sex stegen—definiera endpointen, ladda dokumentet, initiera modellen, hämta och skriva om stycket, ersätta det ursprungliga innehållet och spara filen—har du nu ett återanvändbart mönster för AI‑driven Word‑bearbetning i Java. Utöka detta mönster till batch‑bearbetning, flerspråkig översättning eller automatiserad kontraktsgranskning, så får du kraftfull dokumentautomation utan att någonsin lämna ditt Java‑kodbas.

---

**Senast uppdaterad:** 2026-12-22  
**Testat med:** Aspose.Words for Java 23.9  
**Författare:** Aspose

## Relaterade handledningar

- [Skapa Word-dokument Java med anpassad LLM‑grammatikgranskning](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrera AI med Aspose.Words för Java API för att automatisera DOCX‑ och PDF‑dokumentbehandling – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words textbehandling](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}