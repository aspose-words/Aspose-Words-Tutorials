---
category: general
date: 2026-12-20
description: Skapa ett tomt Word‑dokument i Java med Aspose.Words och lär dig hur
  du infogar en ActiveX‑kommandoknapp, ställer in knappens dimensioner och sparar
  filen.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: sv
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Skapa ett tomt Word‑dokument och lägg till en ActiveX‑knapp i Java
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
title: Skapa ett tomt Word‑dokument och lägg till en ActiveX‑knapp i Java
url: /sv/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa ett tomt Word-dokument och lägg till en ActiveX-knapp i Java

Om du behöver **skapa ett tomt Word-dokument** i Java visar den här guiden hur du gör med Aspose.Words. Du kommer också att lära dig **hur du infogar en ActiveX-knapp**, konfigurerar dess storlek och sparar den slutliga filen. Stegen fungerar med vilken modern JDK som helst och den kostnadsfria Aspose.Words för Java‑utvärderingsversionen.

Att skapa en Word‑fil programatiskt sparar dig från manuell formatering och möjliggör automatiserad rapportgenerering. I slutet av den här handledningen har du en `.docx`‑fil som innehåller en ActiveX‑kommandoknapp med etiketten “Click Me”.

## Förutsättningar

- Java 17 eller senare installerat
- Maven eller Gradle för beroendehantering
- En Aspose.Words för Java‑licens (eller utvärderingsversionen)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Grundläggande kunskaper i Java‑programmering

> **Proffstips:** När du kör exemplet för första gången skriver Aspose.Words en temporär licensfil. Behåll filen bredvid din kompilerade JAR för att undvika utvärderingsvarningar.

## Skapa ett tomt Word-dokument med Aspose.Words

Det första steget är att instansiera ett `Document`‑objekt. Ett tomt `Document` representerar en helt ny Word‑fil som inte innehåller några stycken, tabeller eller andra element.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` tillhandahåller ett flytande API för att lägga till innehåll, infoga kontroller och navigera i dokumentträdet. Vid detta tillfälle finns filen fortfarande i minnet; inget har skrivits till disk.

## Hur man infogar en ActiveX‑knapp i Word‑dokumentet

Aspose.Words exponerar klassen `Forms2OleControl` för att arbeta med äldre ActiveX‑kontroller. Följande anrop skapar en **CommandButton**‑kontroll och placerar markören vid infogningspunkten.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

`insertForms2OleControl`‑metoden returnerar ett handtag som du kan konfigurera innan dokumentet sparas. Detta är kärnan i **hur man infogar en activex‑knapp** i en Word‑fil med Java.

## Hur man ställer in knappens dimensioner

En knapp som är för liten eller felplacerad ser oprofessionell ut. Du kan justera dess bredd, höjd och koordinater via kontrollens egenskaper.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Dessa fyra rader svarar på **hur man ställer in knappens dimensioner** på ett pålitligt sätt. Värdena uttrycks i punkter (1 pt = 1/72 tum), vilket matchar Words interna mätsystem.

## Ställ in knappens rubrik

Texten som visas på knappen styrs av egenskapen `Caption`. Att ange en tydlig etikett förbättrar användbarheten.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Du kan ersätta `"Click Me"` med vilken sträng som helst som passar din applikation, till exempel `"Submit"` eller `"Generate Report"`.

## Spara och verifiera Word‑filen

Till sist, skriv dokumentet till disk. Filen kommer att innehålla den tomma sidan och den nyinfogade ActiveX‑knappen.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Efter att ha kört programmet, öppna `output/CommandButton.docx` i Microsoft Word. Du bör se en enda sida med en knapp placerad på de koordinater du angav. Att klicka på knappen i Word kommer att utlösa standard‑ActiveX‑beteendet (vilket vanligtvis är en ingen‑operation om du inte bifogar ett makro).

### Förväntat resultat

- En fil med namnet `CommandButton.docx` placerad i `output`‑mappen.
- Dokumentet innehåller en tom sida.
- En ActiveX **CommandButton** visas vid (100 pt, 150 pt) med en storlek på 120 pt × 30 pt och rubriken “Click Me”.

## Fullt, körbart exempel

Nedan är den kompletta källfilen som du kan kopiera in i din IDE. Alla nödvändiga importeringar är inkluderade, och koden följer den steg‑för‑steg‑struktur som beskrivits ovan.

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

## Vanliga frågor och kantfall

| Question | Answer |
|----------|--------|
| **Fungerar knappen i alla versioner av Word?** | CommandButton är en äldre ActiveX‑kontroll som stöds av skrivbordsversionerna av Word på Windows. Den visas inte i Word för macOS eller Word Online. |
| **Kan jag lägga till ett klick‑hanterings‑makro programatiskt?** | Aspose.Words bäddar inte in VBA‑kod. Du måste lägga till ett makro manuellt eller via Word‑objektmodellen efter att dokumentet har genererats. |
| **Vad händer om jag behöver en annan kontrollerstyp?** | Byt ut `Forms2OleControlType.COMMAND_BUTTON` mot något annat enum‑värde, till exempel `CHECK_BOX` eller `OPTION_BUTTON`. |
| **Hur ändrar man knappens teckensnitt eller färg?** | Använd metoderna `setFontName`, `setFontSize` och `setForeColor` på `Forms2OleControl`‑objektet. |
| **Finns det ett sätt att infoga knappen i ett befintligt dokument?** | Läs in den befintliga filen med `new Document("Existing.docx")` och följ sedan samma infogningssteg. |

## Nästa steg

- Utforska **create word document java**‑tekniker för att lägga till tabeller, bilder och formaterad text.
- Kombinera knappen med ett VBA‑makro för att utföra anpassade åtgärder när användaren klickar på den.
- Använd Aspose.Words mail‑merge‑funktion för att generera personliga brev som inkluderar ActiveX‑kontroller.
- För plattformsoberoende lösningar, överväg att använda innehållskontroller (`StructuredDocumentTag`) istället för ActiveX, vilka stöds i Word för webben.

---

Genom att följa den här handledningen vet du nu hur du **skapar ett tomt Word‑dokument**, **infogar en ActiveX‑kommandoknapp** och **ställer in knappens dimensioner** med Java. Metoden fungerar med vilken modern JDK som helst och ger dig full programmatisk kontroll över Word‑filer, vilket möjliggör automatiserad dokumentgenerering för rapporter, formulär och interaktiva mallar.

## Vad bör du lära dig härnäst?

Följande handledningar täcker närliggande ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig behärska ytterligare API‑funktioner och utforska alternativa implementeringsmetoder i dina egna projekt.

- [Skapa ett tomt Word-dokument och lägg till en ActiveX‑knapp (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Hur man infogar en kommandoknapp i ett Word‑dokument med Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Hur man skapar ett tomt Word‑dokument med Aspose.Words för Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}