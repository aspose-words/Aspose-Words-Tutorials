---
category: general
date: 2026-12-20
description: Utwórz pusty dokument Word w Javie przy użyciu Aspose.Words i dowiedz
  się, jak wstawić przycisk polecenia ActiveX, ustawić wymiary przycisku oraz zapisać
  plik.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: pl
lastmod: 2026-12-20
og_description: Utwórz pusty dokument Word w Javie przy użyciu Aspose.Words, następnie
  wstaw przycisk polecenia ActiveX, ustaw jego wymiary i zapisz wynik.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Utwórz pusty dokument Word i dodaj przycisk ActiveX w Javie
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
title: Utwórz pusty dokument Word i dodaj przycisk ActiveX w Javie
url: /pl/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz pusty dokument Word i dodaj przycisk ActiveX w Javie

Jeśli potrzebujesz **utworzyć pusty dokument Word** w Javie, ten przewodnik pokaże Ci, jak to zrobić przy użyciu Aspose.Words. Dowiesz się także **jak wstawić przycisk ActiveX**, skonfigurować jego rozmiar i zapisać ostateczny plik. Kroki działają z dowolnym nowoczesnym JDK oraz darmową wersją próbną Aspose.Words for Java.

Programowe tworzenie pliku Word oszczędza ręcznego formatowania i umożliwia automatyczne generowanie raportów. Po zakończeniu tego samouczka będziesz mieć plik `.docx`, który zawiera przycisk ActiveX typu CommandButton oznaczony „Click Me”.

## Wymagania wstępne

- Java 17 lub nowsza zainstalowana
- Maven lub Gradle do zarządzania zależnościami
- Licencja Aspose.Words for Java (lub wersja ewaluacyjna)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Podstawowa znajomość programowania w Javie

> **Pro tip:** Gdy uruchomisz przykład po raz pierwszy, Aspose.Words zapisze tymczasowy plik licencyjny. Umieść go obok skompilowanego JAR‑a, aby uniknąć ostrzeżeń o wersji ewaluacyjnej.

## Utwórz pusty dokument Word przy użyciu Aspose.Words

Pierwszym krokiem jest utworzenie obiektu `Document`. Pusty `Document` reprezentuje nowy plik Word, który nie zawiera żadnych akapitów, tabel ani innych elementów.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` udostępnia płynne API do dodawania treści, wstawiania kontrolek i nawigacji po drzewie dokumentu. W tym momencie plik istnieje tylko w pamięci; nic nie zostało jeszcze zapisane na dysku.

## Jak wstawić przycisk ActiveX do dokumentu Word

Aspose.Words udostępnia klasę `Forms2OleControl` do pracy ze starszymi kontrolkami ActiveX. Poniższe wywołanie tworzy kontrolkę **CommandButton** i ustawia kursor w miejscu wstawienia.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Metoda `insertForms2OleControl` zwraca uchwyt, który możesz skonfigurować przed zapisaniem dokumentu. To jest sedno **jak wstawić przycisk activex** do pliku Word przy użyciu Javy.

## Jak ustawić wymiary przycisku

Przycisk, który jest za mały lub źle wyrównany, wygląda nieprofesjonalnie. Możesz dostosować jego szerokość, wysokość i współrzędne za pomocą właściwości kontrolki.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Te cztery linie odpowiadają na pytanie **jak ustawić wymiary przycisku** w sposób niezawodny. Wartości podawane są w punktach (1 pt = 1/72 cala), co odpowiada wewnętrznemu systemowi pomiarowemu Worda.

## Ustaw podpis przycisku

Tekst wyświetlany na przycisku kontrolowany jest przez właściwość `Caption`. Ustawienie czytelnej etykiety poprawia użyteczność.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Możesz zamienić `"Click Me"` na dowolny ciąg znaków pasujący do Twojej aplikacji, np. `"Submit"` lub `"Generate Report"`.

## Zapisz i zweryfikuj plik Word

Na koniec zapisz dokument na dysku. Plik będzie zawierał pustą stronę oraz nowo wstawiony przycisk ActiveX.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Po uruchomieniu programu otwórz `output/CommandButton.docx` w Microsoft Word. Powinieneś zobaczyć jedną stronę z przyciskiem umieszczonym w określonych współrzędnych. Kliknięcie przycisku w Wordzie wywoła domyślne zachowanie ActiveX (zwykle nic nie robi, chyba że podłączysz makro).

### Oczekiwany wynik

- Plik o nazwie `CommandButton.docx` znajdujący się w folderze `output`.
- Dokument zawiera jedną pustą stronę.
- ActiveX **CommandButton** jest wyświetlany w położeniu (100 pt, 150 pt) o rozmiarze 120 pt × 30 pt i podpisie „Click Me”.

## Pełny, gotowy do uruchomienia przykład

Poniżej znajduje się kompletny plik źródłowy, który możesz skopiować do swojego IDE. Wszystkie wymagane importy są uwzględnione, a kod podąża za opisanym krok po kroku podejściem.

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

## Częste pytania i przypadki brzegowe

| Pytanie | Odpowiedź |
|----------|--------|
| **Czy przycisk będzie działał we wszystkich wersjach Worda?** | CommandButton jest starszą kontrolką ActiveX obsługiwaną przez wersje desktopowe Worda na Windows. Nie pojawia się w Word dla macOS ani w Word Online. |
| **Czy mogę programowo dodać makro obsługujące kliknięcie?** | Aspose.Words nie osadza kodu VBA. Musisz dodać makro ręcznie lub za pomocą modelu obiektowego Worda po wygenerowaniu dokumentu. |
| **Co jeśli potrzebuję innego typu kontrolki?** | Zamień `Forms2OleControlType.COMMAND_BUTTON` na dowolną inną wartość wyliczeniową, np. `CHECK_BOX` lub `OPTION_BUTTON`. |
| **Jak zmienić czcionkę lub kolor przycisku?** | Użyj metod `setFontName`, `setFontSize` i `setForeColor` na obiekcie `Forms2OleControl`. |
| **Czy istnieje sposób wstawienia przycisku do istniejącego dokumentu?** | Załaduj istniejący plik za pomocą `new Document("Existing.docx")`, a następnie wykonaj te same kroki wstawiania. |

## Kolejne kroki

- Poznaj techniki **create word document java** umożliwiające dodawanie tabel, obrazów i formatowanego tekstu.
- Połącz przycisk z makrem VBA, aby wykonywać niestandardowe akcje po kliknięciu przez użytkownika.
- Skorzystaj z funkcji scalania korespondencji Aspose.Words, aby generować spersonalizowane listy zawierające kontrolki ActiveX.
- Dla rozwiązań wieloplatformowych rozważ użycie Kontrolek Treści (`StructuredDocumentTag`) zamiast ActiveX, które są obsługiwane w Wordzie w przeglądarce.

---

Postępując zgodnie z tym samouczkiem, teraz wiesz, jak **utworzyć pusty dokument Word**, **wstawić przycisk ActiveX**, oraz **ustawić wymiary przycisku** przy użyciu Javy. Podejście działa z dowolnym nowoczesnym JDK i daje pełną kontrolę programistyczną nad plikami Word, umożliwiając automatyczne generowanie dokumentów dla raportów, formularzy i interaktywnych szablonów.

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Utwórz pusty dokument Word i dodaj przycisk ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Jak wstawić przycisk polecenia w dokumencie Word przy użyciu Javy](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Jak utworzyć pusty dokument Word przy użyciu Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}