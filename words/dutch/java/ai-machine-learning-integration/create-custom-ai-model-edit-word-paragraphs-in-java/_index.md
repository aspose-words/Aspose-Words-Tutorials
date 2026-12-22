---
category: general
date: 2026-12-22
description: Leer hoe je een aangepast AI-model maakt in Java met Aspose.Words, een
  lokale LLM integreert en Word-paragrafen bewerkt om de tekst formeler te maken of
  de alinea-tekst te vervangen.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Leer hoe je een aangepast AI-model maakt in Java met Aspose.Words,
  een lokale LLM integreert en Word-paragrafen bewerkt om de tekst formeler te maken
  of de alinea-tekst te vervangen.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Maak een aangepast AI-model om Word-paragrafen te bewerken in Java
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
title: Maak een aangepast AI-model om Word-paragrafen te bewerken in Java
url: /nl/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak een aangepast AI‑model – bewerk Word‑alinea's in Java

Heb je ooit **create custom AI model** moeten maken dat een alinea in een Word‑bestand kan verfijnen? Misschien heb je een stapel contracten die allemaal een beetje te informeel klinken, en wil je de tekst formeler maken met één regel code. Het goede nieuws is dat je precies dat kunt doen—geen externe services, geen zware SDK's, alleen Aspose.Words for Java en een OpenAI‑compatibel eindpunt.

In deze tutorial lopen we stap voor stap door alles wat nodig is om **create custom AI model** te maken, het te koppelen aan een lokale LLM‑server, en vervolgens te gebruiken om *alinea‑tekst te vervangen* door een formelere versie. Aan het einde heb je een uitvoerbaar Java‑programma dat **edit paragraph with AI**, een Word‑alinea herschrijft, en het resultaat terug opslaat op schijf. Geen poespas, alleen een praktische oplossing die je kunt kopiëren‑plakken in je eigen project.

> **Wat je nodig hebt**  
> • Java 17 of nieuwer (de code compileert ook met eerdere versies, maar 17 is de optimale keuze)  
> • Aspose.Words for Java 23.9 (of de nieuwste release)  
> • Een draaiende OpenAI‑compatibele LLM‑server (bijv. Ollama, LocalAI) die luistert op `http://localhost:8000/v1`  
> • Een invoer‑Word‑document (`input.docx`) geplaatst in een map die je beheert  

Als je je afvraagt *waarom een aangepast model bouwen* in plaats van direct OpenAI aan te roepen, is het antwoord flexibiliteit: je beheert het eindpunt, je kunt modellen wisselen zonder code‑wijzigingen, en je houdt API‑sleutels uit je broncode‑repository. Laten we beginnen.

## Snelle antwoorden
- **Kan ik een lokale LLM gebruiken?** Ja, wijs `AiModelEndpoint` simpelweg naar `http://localhost:8000/v1`.  
- **Heb ik een internetverbinding nodig?** Nee, een lokale server werkt offline nadat hij is gestart.  
- **Welke Aspose.Words‑versie is vereist?** Versie 23.9 of nieuwer.  
- **Wordt opmaak behouden?** De alinea‑stijl blijft intact omdat we alleen de tekstruns vervangen.  
- **Hoe lang duurt de demo?** Minder dan een minuut voor een typische alinea van 200 woorden op een moderne laptop.

## Wat is create custom AI model?
`create custom AI model` verwijst naar het configureren van Aspose.Words om een extern, OpenAI‑compatibel taalmodel aan te roepen dat je zelf host. Hiermee kun je AI‑gedreven bewerkingen uitvoeren zonder gegevens naar een cloud‑service van derden te sturen, waardoor je volledige controle hebt over privacy, latentie en modelversies, terwijl de integratie eenvoudig blijft.

## Waarom een lokale LLM gebruiken voor het bewerken van Word‑alinea's?
Een lokale LLM geeft je volledige controle over gegevensprivacy, latentie en modelversies. Aspose.Words kan communiceren met elk eindpunt dat het OpenAI‑chat‑schema volgt, zodat je van Ollama naar Azure OpenAI kunt schakelen door slechts één URL en API‑sleutel te wijzigen.

## Create custom AI model – installatie en configuratie

Eerst moeten we Aspose.Words vertellen waar onze LLM zich bevindt. De `AiModelEndpoint`‑klasse bevat de URL en een optionele API‑sleutel. Omdat we een lokale server gebruiken, kan de sleutel een lege string zijn, maar de parameter is wel vereist.

**Direct antwoord:** Definieer een `AiModelEndpoint` met de lokale server‑URL en een lege API‑sleutel; dit object vertelt Aspose.Words waar alle AI‑verzoeken naartoe moeten.

`AiModelEndpoint` is een eenvoudige container die het eindpuntadres en het authenticatietoken voor de AI‑service opslaat.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** Als je ooit overschakelt naar een gehost model (bijv. Azure OpenAI), wijzig dan gewoon de URL en sleutel—geen andere code‑aanpassingen nodig.

## Laad het Word‑document

Nu laden we het bronbestand in het geheugen. `Document` kan `.docx`, `.doc`, `.rtf` en vele andere formaten lezen, maar voor dit voorbeeld blijven we bij `.docx`.

**Direct antwoord:** Instantieer een `Document`‑object met het pad naar `input.docx`; Aspose.Words laadt het bestand in een bewerkbaar objectmodel.

`Document` is het top‑level object van Aspose.Words dat één Word‑bestand in het geheugen vertegenwoordigt.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Zorg ervoor dat `YOUR_DIRECTORY` naar een echte map wijst; anders krijg je een `FileNotFoundException`. In een productie‑applicatie kun je het pad als command‑line‑argument doorgeven of uit een configuratiebestand lezen.

## Initialiseert het aangepaste AI‑model

We maken een `AiModel` van het type `CUSTOM` en geven het het eindpunt dat we eerder hebben gedefinieerd. Dit vertelt Aspose.Words om alle AI‑aanroepen via onze eigen server te routeren.

**Direct antwoord:** Bouw een `AiModel` met `AiModelType.CUSTOM` en de eerder gemaakte `AiModelEndpoint`; Aspose.Words gebruikt dit model voor elke `editText`‑aanroep.

`AiModel` omsluit het modeltype, eindpunt en optionele modelnaam, waardoor Aspose.Words de juiste JSON‑payload voor de LLM kan genereren.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` vertegenwoordigt de AI‑modelconfiguratie die Aspose.Words gebruikt bij communicatie met de taalservice.

## Haal de eerste alinea op en herschrijf deze

Hier komt het moment dat we **tekst formeler maken**. We pakken de eerste alinea, sturen de ruwe tekst naar het model met een prompt, en ontvangen de bewerkte versie.

**Direct antwoord:** Roep `editText` aan op de tekst van de eerste alinea met de prompt “Make it more formal”; de methode retourneert de herziene string van de LLM.

`editText` stuurt een JSON‑payload zoals `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` naar het geconfigureerde eindpunt en geeft de reactie van het model terug.  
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

`editText` verzendt de alinea‑tekst naar het AI‑model en retourneert de aangepaste inhoud als platte string.

> **Waarom dit werkt:** De LLM ziet de originele alinea en de instructie, en beantwoordt met de herschreven tekst.

## Vervang de oorspronkelijke alinea‑inhoud

Nu **vervangen we alinea‑tekst** binnen het Word‑objectmodel. We wissen alle bestaande runs (de laag‑niveau tekststukken) en voegen een nieuwe `Run` toe die de AI‑gegenereerde string bevat.

**Direct antwoord:** Verwijder alle bestaande `Run`‑objecten uit de alinea, voeg vervolgens een nieuwe `Run` toe die de AI‑gegenereerde tekst bevat, waarbij de alinea‑stijl behouden blijft.

`Run` vertegenwoordigt een aaneengesloten reeks tekens met dezelfde opmaak. Door een nieuwe `Run` binnen de bestaande `Paragraph` te maken, behoud je de oorspronkelijke stijl terwijl je de tekst verwisselt.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` is een segment tekst met uniforme opmaak binnen een alinea.

Wees voorzichtig om niet `firstParagraph.setText()` aan te roepen—die methode zou alle opmaak verwijderen. Het gebruik van `Run` behoudt de alinea‑stijl (kop, opsomming, enz.) terwijl de eigenlijke tekens worden vervangen.

## Sla het bewerkte document op

Tot slot schrijven we het aangepaste document terug naar schijf. Je kunt het originele bestand overschrijven of, zoals we hier doen, een nieuwe kopie maken.

**Direct antwoord:** Roep `document.save("output.docx")` aan om de wijzigingen weg te schrijven; Aspose.Words handelt alle formaatconversies automatisch af.

`Document.save` bepaalt het uitvoerformaat aan de hand van de bestandsextensie, dus het doorgeven van “output.docx” schrijft een Word‑bestand.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` schrijft het in‑memory document naar een bestand in het opgegeven formaat.

Wanneer je `output.docx` opent, zou de eerste alinea nu aanzienlijk formeler moeten klinken. Als de LLM de instructie niet perfect heeft opgevolgd, kun je de prompt aanpassen of een andere modelversie proberen.

## Volledig werkend voorbeeld

Hieronder staat het complete programma—kopieer het naar `LlmDemo.java`, pas de paden aan, en voer het uit met `javac` + `java`.

**Direct antwoord:** Het volledige voorbeeld koppelt eindpuntconfiguratie, documentladen, AI‑modelinitialisatie, tekstrevisie en opslaan—alles in één `main`‑methode.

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

**Verwachte output:** Open `output.docx` en je ziet de originele alinea getransformeerd. Bijvoorbeeld, een informele zin als “We’ll get the thing done soon.” kan worden “We shall complete the task promptly.” De exacte bewoording hangt af van het gebruikte model.

## Veelgestelde vragen & randgevallen

### Wat als mijn document meerdere secties heeft?

De bovenstaande code raakt alleen de *eerste* alinea van de *eerste* sectie. Om **edit paragraph with AI** over het hele bestand uit te voeren, loop je door `document.getSections()` en vervolgens door elke `section.getBody().getParagraphs()`. Vergeet niet lege alinea's over te slaan, anders ontvangt de LLM een lege string en geeft niets terug.

### Hoe ga ik om met lange alinea's die de token‑limiet overschrijden?

De meeste LLM's beperken invoer tot ongeveer 4 000 tokens. Als een alinea uitzonderlijk lang is, splits deze dan in kleinere stukken voordat je `editText` aanroept. Je kunt dezelfde `AiModel`‑instantie hergebruiken; houd alleen rekening met eventuele rate‑limits van je lokale server. Splitsen zorgt ervoor dat elk verzoek binnen het token‑venster van het model blijft en voorkomt afkappingsfouten.

### Kan ik een andere instructie gebruiken, zoals “samenvatten” of “vertalen naar het Frans”?

Zeker. Het tweede argument van `editText` is vrije tekst. Voor een samenvatting kun je `"Summarize in one sentence"` doorgeven. Voor vertaling kun je `"Translate to French, keep the tone formal"` gebruiken. Deze flexibiliteit laat je **replace paragraph text** voor vele scenario's toepassen zonder code te wijzigen.

### Wat als mijn LLM‑server HTTPS vereist met een zelf‑ondertekend certificaat?

`AiModelEndpoint` accepteert een URL met `https://`. Als het certificaat niet vertrouwd wordt, moet je de SSL‑context van Java configureren om het te vertrouwen, of de server laten draaien met een geldig certificaat. Die configuratie valt buiten de reikwijdte van deze tutorial maar is goed gedocumenteerd in de Java‑SSL‑handleidingen.

## Tips voor productie‑klare integratie

| Tip | Waarom het belangrijk is |
|-----|--------------------------|
| **Cache het eindpunt** | Het opnieuw aanmaken van `AiModelEndpoint` bij elk verzoek voegt overhead toe. |
| **Batchbewerkingen** | Als je veel alinea's hebt, stuur ze dan in één verzoek (bijv. JSON‑array) om latentie te verminderen. |
| **Valideer LLM‑output** | Controleer altijd of de geretourneerde string niet null of leeg is voordat je deze invoegt. |
| **Log prompts en reacties** | Handig voor debugging en compliance bij het herschrijven van juridische tekst. |
| **Graceful fallback** | Als de LLM offline is, val terug op de originele alinea of een eenvoudige heuristische herschrijving. |

## Veelgestelde vragen

**Q: Kan ik deze aanpak gebruiken met een cloud‑gehoste LLM zoals Azure OpenAI?**  
Ja. Vervang de eindpunt‑URL door het Azure OpenAI‑eindpunt en geef de Azure API‑sleutel op in de `AiModelEndpoint`. De rest van de code—including modelinitialisatie, `editText`‑aanroepen en documentafhandeling—blijft ongewijzigd, zodat je met minimale inspanning tussen lokale en cloud‑services kunt schakelen.

**Q: Is een commerciële licentie vereist voor Aspose.Words?**  
Voor productie‑implementaties is een geldige Aspose.Words‑licentie vereist; zonder licentie zie je evaluatiewatermerken en beperkte functionaliteit. Voor ontwikkeling en testen kun je de gratis evaluatielicentie gebruiken, die volledige functionaliteit biedt voor een beperkte periode.

**Q: Hoe schaalt de prestaties bij grote documenten?**  
Omdat we één alinea per keer bewerken en het document slechts één keer laden, blijft het geheugenverbruik laag, zelfs bij bestanden van 500 pagina's. De doorslaggevende factor is de latentie van elk LLM‑verzoek, dus batch‑verwerking of een snellere lokale model kan de totale doorvoersnelheid aanzienlijk verbeteren.

**Q: Wat als de LLM markup of HTML retourneert?**  
De `editText`‑methode retourneert platte tekst. Als je model is ingesteld om HTML te produceren, moet je tags verwijderen (bijv. met Jsoup) voordat je de string in de `Run` invoegt. Zo blijft het Word‑document schoon en vrij van ongewenste markup.

**Q: Kan ik ook andere bestandsformaten targeten, zoals PDF?**  
Ja. Aspose.Words kan PDF laden als document, maar direct PDF‑tekst bewerken is beperkt; eerst converteren naar DOCX levert de beste resultaten. Na bewerking kun je het document weer opslaan als PDF met `document.save("output.pdf")`.

## Conclusie

We hebben laten zien hoe je **create custom AI model** met Aspose.Words kunt maken, verbinden met een OpenAI‑compatibel eindpunt, en vervolgens **edit paragraph with AI** om **tekst formeler te maken**. Door de zes stappen te volgen—definieer het eindpunt, laad het document, initialiseert het model, haal en herschrijf de alinea, vervang de originele inhoud, en sla het bestand op—heb je nu een herbruikbaar patroon voor AI‑gedreven Word‑verwerking in Java. Breid dit patroon uit naar batchverwerking, meertalige vertaling of geautomatiseerde contractreview, en je ontgrendelt krachtige documentautomatisering zonder ooit je Java‑code te verlaten.

---

**Laatst bijgewerkt:** 2026-12-22  
**Getest met:** Aspose.Words for Java 23.9  
**Auteur:** Aspose

## Gerelateerde tutorials

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}