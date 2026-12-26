---
category: general
date: 2026-12-22
description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
  a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
  text.
draft: false
images:
- /java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/og-image.png
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
language: en
lastmod: 2026-12-22
og_description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
  a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
  text.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Create custom AI model to edit Word paragraphs in Java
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
title: Create custom AI model to edit Word paragraphs in Java
url: /java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Create custom AI model – edit Word paragraphs in Java

Ever needed to **create custom AI model** that can polish a paragraph inside a Word file? Maybe you have a batch of contracts that all sound a little too casual, and you’d love to make text more formal with a single line of code. The good news is you can do exactly that—no external services, no heavyweight SDKs, just Aspose.Words for Java and an OpenAI‑compatible endpoint.

In this tutorial we’ll walk through every step required to **create custom AI model**, hook it up to a local LLM server, and then use it to *replace paragraph text* with a more formal version. By the end you’ll have a runnable Java program that **edit paragraph with AI**, rewrites a Word paragraph, and saves the result back to disk. No fluff, just a practical solution you can copy‑paste into your own project.

> **What you’ll need**  
> • Java 17 or newer (the code compiles with earlier versions, but 17 is the sweet spot)  
> • Aspose.Words for Java 23.9 (or the latest release)  
> • A running OpenAI‑compatible LLM server (e.g., Ollama, LocalAI) listening on `http://localhost:8000/v1`  
> • An input Word document (`input.docx`) placed in a folder you control  

If you’re wondering *why bother building a custom model* instead of calling OpenAI directly, the answer is flexibility: you control the endpoint, you can swap models without code changes, and you keep any API keys out of your source repository. Let’s dive in.

## Quick answers
- **Can I use a local LLM?** Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.  
- **Do I need an internet connection?** No, a local server works offline after it’s started.  
- **Which Aspose.Words version is required?** Version 23.9 or newer.  
- **Will formatting be preserved?** The paragraph style stays intact because we replace only the text runs.  
- **How long does the demo take?** Under a minute for a typical 200‑word paragraph on a modern laptop.

## What is create custom AI model?
`create custom AI model` refers to configuring Aspose.Words to call an external, OpenAI‑compatible language model that you host yourself. This lets you run AI‑driven edits without sending data to a third‑party cloud service, giving you full control over privacy, latency, and model versioning while keeping the integration simple.

## Why use a local LLM for editing Word paragraphs?
Using a local LLM gives you full control over data privacy, latency, and model versioning. Aspose.Words can talk to any endpoint that follows the OpenAI chat schema, so you can switch from Ollama to Azure OpenAI by changing just one URL and API key.

## Create custom AI model – setup and configuration

First we need to tell Aspose.Words where our LLM lives. The `AiModelEndpoint` class holds the URL and optional API key. Because we’re using a local server, the key can be an empty string, but the parameter is required.

**Direct answer:** Define an `AiModelEndpoint` with the local server URL and an empty API key; this object tells Aspose.Words where to send all AI requests.

`AiModelEndpoint` is a simple container that stores the endpoint address and authentication token for the AI service.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Pro tip:** If you ever switch to a hosted model (e.g., Azure OpenAI), just change the URL and key—no other code changes needed.

## Load the Word document

Now we bring the source file into memory. `Document` can read `.docx`, `.doc`, `.rtf`, and many other formats, but for this example we stick with `.docx`.

**Direct answer:** Instantiate a `Document` object with the path to `input.docx`; Aspose.Words loads the file into a manipulable object model.

`Document` is Aspose.Words' top‑level object that represents a single Word file in memory.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Make sure `YOUR_DIRECTORY` points to a real folder; otherwise you’ll hit a `FileNotFoundException`. In a real‑world app you might pass the path as a command‑line argument or read it from a config file.

## Initialize the custom AI model

We create an `AiModel` of type `CUSTOM` and give it the endpoint we defined earlier. This tells Aspose.Words to route all AI calls through our own server.

**Direct answer:** Build an `AiModel` with `AiModelType.CUSTOM` and the previously created `AiModelEndpoint`; Aspose.Words will use this model for every `editText` call.

`AiModel` encapsulates the model type, endpoint, and optional model name, allowing Aspose.Words to generate the correct JSON payload for the LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` represents the AI model configuration that Aspose.Words uses when communicating with the language service.

## Retrieve and rewrite the first paragraph

Here’s where we actually **make text more formal**. We grab the first paragraph, send its raw text to the model with a prompt, and receive the edited version.

**Direct answer:** Call `editText` on the first paragraph’s text with the prompt “Make it more formal”; the method returns the revised string from the LLM.

`editText` sends a JSON payload like `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` to the configured endpoint and returns the model’s reply.  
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

`editText` sends the paragraph text to the AI model and returns the revised content as a plain string.

> **Why this works:** The LLM sees the original paragraph and the instruction, then replies with the revised text.

## Replace the original paragraph content

Now we **replace paragraph text** inside the Word object model. We clear out any existing runs (the low‑level pieces of text) and insert a new `Run` containing the AI‑generated string.

**Direct answer:** Remove all existing `Run` objects from the paragraph, then add a new `Run` that contains the AI‑generated text, preserving the paragraph’s style.

`Run` represents a contiguous run of characters with the same formatting. By creating a new `Run` inside the existing `Paragraph`, you keep the original style while swapping the text.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` is a segment of text with uniform formatting within a paragraph.

Be careful not to call `firstParagraph.setText()`—that method would strip out any formatting. Using `Run` preserves the paragraph’s style (heading, bullet, etc.) while swapping the actual characters.

## Save the edited document

Finally, we write the modified document back to disk. You can overwrite the original file or, as we do here, create a fresh copy.

**Direct answer:** Invoke `document.save("output.docx")` to write the changes; Aspose.Words handles all format conversions automatically.

`Document.save` determines the output format from the file extension, so passing “output.docx” writes a Word file.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` writes the in‑memory document to a file in the specified format.

When you open `output.docx` you should see the first paragraph now sounding considerably more formal. If the LLM didn’t follow the instruction perfectly, you can tweak the prompt or try a different model version.

## Full working example

Below is the complete program—copy it into `LlmDemo.java`, adjust the paths, and run it with `javac` + `java`.

**Direct answer:** The full example ties together endpoint configuration, document loading, AI model initialization, text editing, and saving—all in a single `main` method.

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

**Expected output:** Open `output.docx` and you’ll see the original paragraph transformed. For example, a casual sentence like “We’ll get the thing done soon.” might become “We shall complete the task promptly.” The exact wording depends on the model you’re using.

## Common questions & edge cases

### What if my document has multiple sections?

The code above only touches the *first* paragraph of the *first* section. To **edit paragraph with AI** across the whole file, loop through `document.getSections()` and then each `section.getBody().getParagraphs()`. Remember to skip empty paragraphs, otherwise the LLM receives an empty string and returns nothing.

### How do I handle large paragraphs that exceed token limits?

Most LLMs cap input at around 4 000 tokens. If a paragraph is unusually long, split it into smaller chunks before calling `editText`. You can reuse the same `AiModel` instance; just be mindful of rate limits on your local server. Splitting ensures each request stays within the model’s token window and avoids truncation errors.

### Can I use a different instruction, like “summarize” or “translate to French”?

Absolutely. The second argument to `editText` is free‑form. For a summary you might pass `"Summarize in one sentence"`. For translation, `"Translate to French, keep the tone formal"` works just as well. This flexibility lets you **replace paragraph text** for many scenarios without changing any code.

### What if my LLM server requires HTTPS with a self‑signed certificate?

`AiModelEndpoint` accepts a URL with `https://`. If the certificate isn’t trusted, you’ll need to configure Java’s SSL context to trust it, or run the server with a valid cert. That setup is outside the scope of this tutorial but well‑documented in the Java SSL guides.

## Tips for production‑ready integration

| Tip | Why it matters |
|-----|----------------|
| **Cache the endpoint** | Re‑creating `AiModelEndpoint` on every request adds overhead. |
| **Batch edits** | If you have many paragraphs, send them in a single request (e.g., JSON array) to reduce latency. |
| **Validate LLM output** | Always check the returned string for null or empty values before inserting. |
| **Log prompts and responses** | Helpful for debugging and for compliance when you’re rewriting legal text. |
| **Graceful fallback** | If the LLM is down, fall back to the original paragraph or a simple heuristic rewrite. |

## Frequently asked questions

**Q: Can I use this approach with a cloud‑hosted LLM like Azure OpenAI?**  
Yes. Replace the endpoint URL with the Azure OpenAI endpoint and provide the Azure API key in the `AiModelEndpoint`. The rest of the code—including model initialization, `editText` calls, and document handling—remains unchanged, so you can switch between local and cloud services with minimal effort.

**Q: Is a commercial license required for Aspose.Words?**  
A valid Aspose.Words license is required for production deployments; without it you’ll see evaluation watermarks and limited functionality. For development and testing you can use the free evaluation license, which provides full feature access for a limited period.

**Q: How does performance scale with large documents?**  
Because we edit one paragraph at a time and only load the document once, memory usage stays low even for 500‑page files. The dominant factor is the latency of each LLM request, so batch‑processing or using a faster local model can significantly improve overall throughput.

**Q: What if the LLM returns markup or HTML?**  
The `editText` method returns plain text. If your model is configured to output HTML, you’ll need to strip tags (e.g., with Jsoup) before inserting the string into the `Run`. This ensures the Word document remains clean and free of unintended markup.

**Q: Can I target other file formats like PDF?**  
Yes. Aspose.Words can load PDF as a document, but editing PDF text directly is limited; converting to DOCX first yields the best results. After editing, you can save the document back to PDF using `document.save("output.pdf")`.

## Conclusion

We’ve shown you how to **create custom AI model** with Aspose.Words, connect it to an OpenAI‑compatible endpoint, and then **edit paragraph with AI** to **make text more formal**. By following the six steps—define the endpoint, load the document, initialize the model, retrieve and rewrite the paragraph, replace the original content, and save the file—you now have a reusable pattern for AI‑driven Word processing in Java. Extend this pattern to batch processing, multi‑language translation, or automated contract review, and you’ll unlock powerful document automation without ever leaving your Java codebase.

---

**Last Updated:** 2026-12-22  
**Tested With:** Aspose.Words for Java 23.9  
**Author:** Aspose

## Related Tutorials

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}