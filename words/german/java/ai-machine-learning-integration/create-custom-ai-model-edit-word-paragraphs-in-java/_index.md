---
category: general
date: 2026-12-22
description: Erfahren Sie, wie Sie in Java mit Aspose.Words ein benutzerdefiniertes
  KI-Modell erstellen, ein lokales LLM integrieren und Word-Absätze bearbeiten, um
  den Text formeller zu gestalten oder Absatztext zu ersetzen.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Erfahren Sie, wie Sie in Java mit Aspose.Words ein benutzerdefiniertes
  KI-Modell erstellen, ein lokales LLM integrieren und Word-Absätze bearbeiten, um
  den Text formeller zu gestalten oder Absatztext zu ersetzen.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Erstelle ein benutzerdefiniertes KI-Modell zum Bearbeiten von Word-Absätzen
  in Java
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
title: Erstelle ein benutzerdefiniertes KI-Modell zum Bearbeiten von Word-Absätzen
  in Java
url: /de/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstelle benutzerdefiniertes KI‑Modell – Word‑Absätze in Java bearbeiten

Haben Sie jemals **benutzerdefiniertes KI‑Modell erstellen** benötigt, das einen Absatz in einer Word‑Datei verfeinern kann? Vielleicht haben Sie einen Stapel Verträge, die alle ein wenig zu lässig klingen, und Sie möchten den Text mit einer einzigen Codezeile formeller machen. Die gute Nachricht ist, dass Sie genau das tun können – ohne externe Dienste, ohne schwere SDKs, nur Aspose.Words für Java und einen OpenAI‑kompatiblen Endpunkt.

In diesem Tutorial führen wir Sie durch jeden Schritt, der nötig ist, um **ein benutzerdefiniertes KI‑Modell zu erstellen**, es an einen lokalen LLM‑Server anzubinden und dann zu verwenden, um *Absatztext* durch eine formellere Version zu ersetzen. Am Ende haben Sie ein ausführbares Java‑Programm, das **Absatz mit KI bearbeiten**, einen Word‑Absatz umschreibt und das Ergebnis wieder auf die Festplatte speichert. Kein Schnickschnack, nur eine praktische Lösung, die Sie in Ihr eigenes Projekt kopieren‑und‑einfügen können.

> **Was Sie benötigen**  
> • Java 17 oder neuer (der Code kompiliert auch mit früheren Versionen, aber 17 ist optimal)  
> • Aspose.Words for Java 23.9 (oder die neueste Version)  
> • Ein laufender OpenAI‑kompatibler LLM‑Server (z. B. Ollama, LocalAI) der auf `http://localhost:8000/v1` lauscht  
> • Ein Eingabe‑Word‑Dokument (`input.docx`) in einem Ordner Ihrer Wahl  

Falls Sie sich fragen, *warum ein benutzerdefiniertes Modell erstellen* statt OpenAI direkt aufzurufen, lautet die Antwort Flexibilität: Sie kontrollieren den Endpunkt, können Modelle ohne Codeänderungen austauschen und halten API‑Schlüssel aus Ihrem Quellcode‑Repository fern. Lassen Sie uns eintauchen.

## Schnelle Antworten
- **Kann ich ein lokales LLM verwenden?** Ja, einfach `AiModelEndpoint` auf `http://localhost:8000/v1` zeigen.  
- **Brauche ich eine Internetverbindung?** Nein, ein lokaler Server funktioniert offline, sobald er gestartet ist.  
- **Welche Aspose.Words‑Version wird benötigt?** Version 23.9 oder neuer.  
- **Wird die Formatierung beibehalten?** Der Absatzstil bleibt erhalten, da wir nur die Text‑Runs ersetzen.  
- **Wie lange dauert die Demo?** Unter einer Minute für einen typischen 200‑Wort‑Absatz auf einem modernen Laptop.

## Was ist ein benutzerdefiniertes KI‑Modell?
`create custom AI model` bezieht sich auf die Konfiguration von Aspose.Words, einen externen, OpenAI‑kompatiblen Sprachmodell‑Dienst aufzurufen, den Sie selbst hosten. Das ermöglicht KI‑gestützte Änderungen, ohne Daten an einen Drittanbieter‑Cloud‑Dienst zu senden, und gibt Ihnen volle Kontrolle über Datenschutz, Latenz und Modellversionierung, während die Integration einfach bleibt.

## Warum ein lokales LLM zum Bearbeiten von Word‑Absätzen verwenden?
Ein lokales LLM gibt Ihnen volle Kontrolle über Datenschutz, Latenz und Modellversionierung. Aspose.Words kann mit jedem Endpunkt kommunizieren, der dem OpenAI‑Chat‑Schema entspricht, sodass Sie von Ollama zu Azure OpenAI wechseln können, indem Sie nur eine URL und einen API‑Schlüssel ändern.

## Erstelle benutzerdefiniertes KI‑Modell – Einrichtung und Konfiguration

Zuerst müssen wir Aspose.Words mitteilen, wo unser LLM läuft. Die Klasse `AiModelEndpoint` enthält die URL und optional den API‑Schlüssel. Da wir einen lokalen Server verwenden, kann der Schlüssel ein leerer String sein, aber der Parameter ist erforderlich.

**Direkte Antwort:** Definieren Sie ein `AiModelEndpoint` mit der URL des lokalen Servers und einem leeren API‑Schlüssel; dieses Objekt teilt Aspose.Words mit, wohin alle KI‑Anfragen gesendet werden.

`AiModelEndpoint` ist ein einfacher Container, der die Endpunktadresse und das Authentifizierungstoken für den KI‑Dienst speichert.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro‑Tipp:** Wenn Sie jemals zu einem gehosteten Modell wechseln (z. B. Azure OpenAI), ändern Sie einfach die URL und den Schlüssel – keine weiteren Code‑Änderungen nötig.

## Word‑Dokument laden

Jetzt laden wir die Quelldatei in den Speicher. `Document` kann `.docx`, `.doc`, `.rtf` und viele andere Formate lesen, aber für dieses Beispiel verwenden wir `.docx`.

**Direkte Antwort:** Instanziieren Sie ein `Document`‑Objekt mit dem Pfad zu `input.docx`; Aspose.Words lädt die Datei in ein manipulierbares Objektmodell.

`Document` ist das Top‑Level‑Objekt von Aspose.Words, das eine einzelne Word‑Datei im Speicher repräsentiert.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Stellen Sie sicher, dass `YOUR_DIRECTORY` auf einen echten Ordner zeigt; sonst erhalten Sie eine `FileNotFoundException`. In einer realen Anwendung könnten Sie den Pfad als Befehlszeilenargument übergeben oder aus einer Konfigurationsdatei lesen.

## Benutzerdefiniertes KI‑Modell initialisieren

Wir erstellen ein `AiModel` vom Typ `CUSTOM` und geben ihm den zuvor definierten Endpunkt. Das weist Aspose.Words an, alle KI‑Aufrufe über unseren eigenen Server zu leiten.

**Direkte Antwort:** Erstellen Sie ein `AiModel` mit `AiModelType.CUSTOM` und dem zuvor erstellten `AiModelEndpoint`; Aspose.Words verwendet dieses Modell für jeden `editText`‑Aufruf.

`AiModel` kapselt den Modelltyp, den Endpunkt und optional den Modellnamen und ermöglicht Aspose.Words, das korrekte JSON‑Payload für das LLM zu erzeugen.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` stellt die KI‑Modellkonfiguration dar, die Aspose.Words bei der Kommunikation mit dem Sprachdienst verwendet.

## Ersten Absatz abrufen und umschreiben

Hier machen wir tatsächlich **den Text formeller**. Wir holen den ersten Absatz, senden dessen Rohtext mit einer Eingabeaufforderung an das Modell und erhalten die bearbeitete Version.

**Direkte Antwort:** Rufen Sie `editText` für den Text des ersten Absatzes mit der Eingabeaufforderung „Make it more formal“ auf; die Methode gibt die überarbeitete Zeichenkette vom LLM zurück.

`editText` sendet ein JSON‑Payload wie `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` an den konfigurierten Endpunkt und gibt die Antwort des Modells zurück.  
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

`editText` sendet den Absatztext an das KI‑Modell und gibt den überarbeiteten Inhalt als einfachen String zurück.

> **Warum das funktioniert:** Das LLM sieht den ursprünglichen Absatz und die Anweisung und antwortet mit dem überarbeiteten Text.

## Originalen Absatzinhalt ersetzen

Jetzt **ersetzen wir den Absatztext** im Word‑Objektmodell. Wir entfernen alle vorhandenen Runs (die Low‑Level‑Textstücke) und fügen einen neuen `Run` ein, der die KI‑generierte Zeichenkette enthält.

**Direkte Antwort:** Entfernen Sie alle vorhandenen `Run`‑Objekte aus dem Absatz und fügen dann einen neuen `Run` hinzu, der den KI‑generierten Text enthält, wobei der Stil des Absatzes erhalten bleibt.

`Run` stellt einen zusammenhängenden Lauf von Zeichen mit derselben Formatierung dar. Durch das Erstellen eines neuen `Run` innerhalb des bestehenden `Paragraph` behalten Sie den ursprünglichen Stil bei, während Sie den Text austauschen.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` ist ein Textsegment mit einheitlicher Formatierung innerhalb eines Absatzes.

Achten Sie darauf, nicht `firstParagraph.setText()` aufzurufen – diese Methode würde jegliche Formatierung entfernen. Die Verwendung von `Run` bewahrt den Stil des Absatzes (Überschrift, Aufzählung usw.), während die eigentlichen Zeichen ausgetauscht werden.

## Bearbeitetes Dokument speichern

Abschließend schreiben wir das modifizierte Dokument zurück auf die Festplatte. Sie können die Originaldatei überschreiben oder, wie wir hier tun, eine neue Kopie erstellen.

**Direkte Antwort:** Rufen Sie `document.save("output.docx")` auf, um die Änderungen zu schreiben; Aspose.Words erledigt alle Formatkonvertierungen automatisch.

`Document.save` ermittelt das Ausgabeformat anhand der Dateierweiterung, sodass das Übergeben von „output.docx“ eine Word‑Datei schreibt.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` schreibt das im Speicher befindliche Dokument in eine Datei im angegebenen Format.

Wenn Sie `output.docx` öffnen, sollte der erste Absatz nun deutlich formeller klingen. Wenn das LLM die Anweisung nicht perfekt befolgt hat, können Sie die Eingabeaufforderung anpassen oder eine andere Modellversion ausprobieren.

## Vollständiges funktionierendes Beispiel

Unten finden Sie das vollständige Programm – kopieren Sie es in `LlmDemo.java`, passen Sie die Pfade an und führen Sie es mit `javac` + `java` aus.

**Direkte Antwort:** Das vollständige Beispiel verbindet Endpunktkonfiguration, Dokumenten‑Laden, KI‑Modell‑Initialisierung, Textbearbeitung und Speichern – alles in einer einzigen `main`‑Methode.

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

**Erwartete Ausgabe:** Öffnen Sie `output.docx` und Sie sehen den ursprünglichen Absatz transformiert. Zum Beispiel könnte ein lockerer Satz wie „We’ll get the thing done soon.“ zu „We shall complete the task promptly.“ werden. Die genaue Formulierung hängt vom verwendeten Modell ab.

## Häufige Fragen & Sonderfälle

### Was ist, wenn mein Dokument mehrere Abschnitte hat?
Der obige Code bearbeitet nur den *ersten* Absatz des *ersten* Abschnitts. Um **Absatz mit KI bearbeiten** im gesamten Dokument, iterieren Sie über `document.getSections()` und dann über jedes `section.getBody().getParagraphs()`. Denken Sie daran, leere Absätze zu überspringen, sonst erhält das LLM einen leeren String und gibt nichts zurück.

### Wie gehe ich mit langen Absätzen um, die Token‑Limits überschreiten?
Die meisten LLMs begrenzen die Eingabe auf etwa 4 000 Tokens. Wenn ein Absatz ungewöhnlich lang ist, teilen Sie ihn vor dem Aufruf von `editText` in kleinere Stücke. Sie können dieselbe `AiModel`‑Instanz wiederverwenden; achten Sie jedoch auf die Rate‑Limits Ihres lokalen Servers. Das Aufteilen stellt sicher, dass jede Anfrage innerhalb des Token‑Fensters des Modells bleibt und Trunkierungsfehler vermieden werden.

### Kann ich eine andere Anweisung verwenden, z. B. „summarize“ oder „translate to French“?
Absolut. Das zweite Argument von `editText` ist frei formulierbar. Für eine Zusammenfassung könnten Sie `"Summarize in one sentence"` übergeben. Für Übersetzung `"Translate to French, keep the tone formal"` funktioniert ebenso gut. Diese Flexibilität ermöglicht es Ihnen, **Absatztext ersetzen** für viele Szenarien, ohne Code zu ändern.

### Was ist, wenn mein LLM‑Server HTTPS mit einem selbstsignierten Zertifikat erfordert?
`AiModelEndpoint` akzeptiert eine URL mit `https://`. Wenn das Zertifikat nicht vertrauenswürdig ist, müssen Sie den SSL‑Kontext von Java so konfigurieren, dass er es akzeptiert, oder den Server mit einem gültigen Zertifikat betreiben. Diese Einrichtung liegt außerhalb des Umfangs dieses Tutorials, ist aber in den Java‑SSL‑Anleitungen gut dokumentiert.

## Tipps für produktionsreife Integration

| Tipp | Warum es wichtig ist |
|-----|----------------------|
| **Cache den Endpunkt** | Das erneute Erstellen von `AiModelEndpoint` bei jeder Anfrage verursacht zusätzlichen Aufwand. |
| **Batch‑Bearbeitungen** | Wenn Sie viele Absätze haben, senden Sie sie in einer einzigen Anfrage (z. B. JSON‑Array), um die Latenz zu reduzieren. |
| **LLM‑Ausgabe validieren** | Überprüfen Sie stets den zurückgegebenen String auf null oder leere Werte, bevor Sie ihn einfügen. |
| **Eingabeaufforderungen und Antworten protokollieren** | Hilfreich für Debugging und für die Einhaltung von Vorschriften, wenn Sie juristischen Text umschreiben. |
| **Sanfter Fallback** | Falls das LLM ausfällt, greifen Sie auf den ursprünglichen Absatz oder eine einfache heuristische Umschreibung zurück. |

## Häufig gestellte Fragen

**Q: Kann ich diesen Ansatz mit einem cloud‑basierten LLM wie Azure OpenAI verwenden?**  
Ja. Ersetzen Sie die Endpunkt‑URL durch den Azure OpenAI‑Endpunkt und geben Sie den Azure‑API‑Schlüssel im `AiModelEndpoint` an. Der Rest des Codes – einschließlich Modellinitialisierung, `editText`‑Aufrufen und Dokumenten‑Handling – bleibt unverändert, sodass Sie mit minimalem Aufwand zwischen lokalen und Cloud‑Diensten wechseln können.

**Q: Wird für Aspose.Words eine kommerzielle Lizenz benötigt?**  
Für den Produktionseinsatz ist eine gültige Aspose.Words‑Lizenz erforderlich; ohne diese sehen Sie Evaluationswasserzeichen und eingeschränkte Funktionalität. Für Entwicklung und Tests können Sie die kostenlose Evaluierungslizenz nutzen, die vollen Funktionszugriff für einen begrenzten Zeitraum bietet.

**Q: Wie skaliert die Leistung bei großen Dokumenten?**  
Da wir jeweils einen Absatz bearbeiten und das Dokument nur einmal laden, bleibt der Speicherverbrauch selbst bei 500‑Seiten‑Dateien gering. Der entscheidende Faktor ist die Latenz jeder LLM‑Anfrage, sodass Batch‑Verarbeitung oder ein schnelleres lokales Modell den Gesamtdurchsatz erheblich verbessern können.

**Q: Was ist, wenn das LLM Markup oder HTML zurückgibt?**  
Die Methode `editText` liefert reinen Text zurück. Wenn Ihr Modell so konfiguriert ist, HTML auszugeben, müssen Sie die Tags (z. B. mit Jsoup) entfernen, bevor Sie die Zeichenkette in den `Run` einfügen. Das stellt sicher, dass das Word‑Dokument sauber bleibt und kein unbeabsichtigtes Markup enthält.

**Q: Kann ich andere Dateiformate wie PDF anvisieren?**  
Ja. Aspose.Words kann PDF als Dokument laden, aber das direkte Bearbeiten von PDF‑Text ist eingeschränkt; die Konvertierung nach DOCX liefert die besten Ergebnisse. Nach der Bearbeitung können Sie das Dokument wieder als PDF speichern mit `document.save("output.pdf")`.

## Fazit

Wir haben Ihnen gezeigt, wie Sie mit Aspose.Words ein **benutzerdefiniertes KI‑Modell** erstellen, es mit einem OpenAI‑kompatiblen Endpunkt verbinden und dann **Absatz mit KI bearbeiten**, um **den Text formeller zu machen**. Indem Sie den sechs Schritten folgen – Endpunkt definieren, Dokument laden, Modell initialisieren, Absatz abrufen und umschreiben, Originalinhalt ersetzen und Datei speichern – haben Sie nun ein wiederverwendbares Muster für KI‑gesteuerte Word‑Verarbeitung in Java. Erweitern Sie dieses Muster für Batch‑Verarbeitung, mehrsprachige Übersetzung oder automatisierte Vertragsprüfung und Sie erhalten leistungsstarke Dokumenten‑Automatisierung, ohne jemals Ihren Java‑Code zu verlassen.

---

**Zuletzt aktualisiert:** 2026-12-22  
**Getestet mit:** Aspose.Words for Java 23.9  
**Autor:** Aspose

## Verwandte Tutorials

- [Word‑Dokument in Java mit benutzerdefinierter LLM‑Grammatikprüfung erstellen](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [KI mit Aspose.Words für Java API integrieren, um DOCX‑ und PDF‑Dokumentenverarbeitung zu automatisieren – KI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Textverarbeitung](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}