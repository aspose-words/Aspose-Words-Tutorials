---
category: general
date: 2026-12-20
description: Utwórz kształt prostokąta w dokumencie Word przy użyciu Javy, następnie
  grupuj kształty w Wordzie, dodaj kształt linii, ustaw kolor wypełnienia i ustaw
  kolor linii.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: pl
lastmod: 2026-12-20
og_description: Create rectangle shape in a Word document using Java, then group shapes
  in Word, add line shape, set fill color, and set line color.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Create rectangle shape and group shapes in Word with Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Utwórz prostokątny kształt i grupuj kształty w Wordzie przy użyciu Javy
url: /pl/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz kształt prostokąta i grupuj kształty w Wordzie przy użyciu Javy

Jeśli potrzebujesz **create rectangle shape** w dokumencie Word przy użyciu Javy, ten przewodnik pokaże Ci dokładnie, jak to zrobić. Dowiesz się także, jak **group shapes in Word**, **add line shape**, **set fill color** i **set line color** — wszystko w jednym, gotowym do uruchomienia przykładzie.

Praca z Wordem programistycznie często przypomina żonglowanie wieloma małymi obiektami. Ten tutorial usuwa zgadywanie, prowadząc Cię krok po kroku, od inicjalizacji dokumentu po zapisanie finalnego pliku. Na końcu będziesz mieć plik `.docx`, który zawiera prostokąt i linię, oba zawarte w `GroupShape`.

## Wymagania wstępne

Przed rozpoczęciem upewnij się, że masz:

* Java 17 (lub dowolny nowszy JDK) zainstalowany.
* Biblioteka Aspose.Words for Java dodana do projektu (koordynaty Maven Central: `com.aspose:aspose-words:23.12`).
* Podstawowa znajomość składni Javy i programowania obiektowego.

Nie są wymagane dodatkowe narzędzia; kod działa na każdej platformie obsługującej Javę.

## Krok 1: Utwórz kształt prostokąta przy użyciu DocumentBuilder

Pierwszym zadaniem jest stworzenie pustego dokumentu i wstawienie prostokąta. Prostokąt później stanie się częścią grupowanego kształtu.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Dlaczego ten krok jest ważny:* `DocumentBuilder` zapewnia wysokopoziomowe API do wstawiania obiektów bezpośrednio do przepływu dokumentu. Tworząc najpierw `GroupShape`, zapewniasz, że zarówno prostokąt, jak i linia dzielą tę samą przestrzeń współrzędnych, co sprawia, że późniejsze pozycjonowanie jest przewidywalne.

## Krok 2: Grupuj kształty w Wordzie przy użyciu GroupShape

`GroupShape` działa jak płótno, które może pomieścić wiele kształtów potomnych. Dodanie prostokąta do grupy utrzymuje go w porządku i umożliwia wspólne transformacje (np. przesuwanie obu kształtów razem).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Wskazówka:* Dostosuj `setLeft` i `setTop`, aby precyzyjnie ustawić prostokąt w miejscu, którego potrzebujesz wewnątrz grupy.

## Krok 3: Dodaj kształt linii do grupy

Teraz wstawiamy linię, która będzie korzystać z tego samego systemu współrzędnych co prostokąt. To pokazuje, jak **add line shape** do grupowanej kolekcji.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Dlaczego to działa:* Wygląd linii jest definiowany przez jej szerokość i właściwości `LineFormat`, a nie przez wysokość. Ustawiając wysokość na `0`, linia pozostaje idealnie pozioma.

## Krok 4: Ustaw kolor wypełnienia dla prostokąta

Prostokąt bez wypełnienia jest niewidoczny na białej stronie. Użyj **set fill color**, aby wyróżnić go.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Praktyczna uwaga:* `java.awt.Color` oferuje szeroką gamę predefiniowanych kolorów. Możesz także tworzyć własne kolory za pomocą `new Color(r, g, b)`.

## Krok 5: Ustaw kolor linii dla linii

Podobnie, linia potrzebuje koloru obrysu, aby była widoczna. Ten krok demonstruje **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Wskazówka:* `LineFormat` kontroluje nie tylko kolor, ale także styl kreski, grubość i zakończenia. Śmiało eksploruj `setWeight`, `setDashStyle` itp., aby uzyskać bogatsze efekty wizualne.

## Krok 6: Zapisz dokument z grupowanymi kształtami

Na koniec zapisz dokument na dysku. Powstały plik zawiera prostokąt i linię, oba wewnątrz jednej grupy.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Oczekiwany rezultat:** Otwierając `GroupShapeDemo.docx` w Microsoft Word zobaczysz jasnoszary prostokąt i niebieską poziomą linię, oba wybieralne jako pojedynczy grupowany obiekt. Możesz je przesuwać, zmieniać rozmiar lub obracać razem, co jest idealne do programowego tworzenia złożonych diagramów.

## Pełny, gotowy do uruchomienia przykład

Poniżej znajduje się kompletny program bez żadnych pominięć. Skopiuj go do pliku `InsertGroupShapeDemo.java`, dodaj zależność Aspose.Words i uruchom.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Uruchom program za pomocą:

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Wygenerowany `GroupShapeDemo.docx` zostanie zapisany w bieżącym katalogu.

## Częste pytania i przypadki brzegowe

| Question | Answer |
|----------|--------|
| **Czy mogę dodać więcej niż dwa kształty?** | Tak. Wywołaj `group.appendChild(yourShape)` dla każdego dodatkowego kształtu. |
| **Co zrobić, jeśli potrzebuję obróconej grupy?** | Po utworzeniu grupy użyj `group.setRotationAngle(angleInDegrees)`, aby obrócić całą kolekcję. |
| **Czy istnieje limit rozmiaru grupy?** | Rozmiar grupy jest definiowany przez wymiary podane w `insertGroupShape(width, height)`. Zwiększ te wartości, jeśli Twoje kształty wykraczają poza bieżące granice. |
| **Jak zmienić obramowanie prostokąta?** | Użyj `rectangle.getLineFormat().setColor(Color.BLACK)` oraz `rectangle.getLineFormat().setWeight(1.0)`, aby ustawić kolor i grubość obramowania. |
| **Jakiej wersji Aspose.Words potrzebuję?** | Kod działa z Aspose.Words for Java 23.12 i nowszymi; wcześniejsze wersje mogą mieć inne sygnatury metod. |

## Zakończenie

Nauczyłeś się, jak **create rectangle shape** w dokumencie Word przy użyciu Javy, **group shapes in Word**, **add line shape**, **set fill color** i **set line color**. Ten kompleksowy przykład daje solidne podstawy do budowania bogatszych dokumentów Word programistycznie.

Następnie rozważ eksplorację:

* **Dodawanie tekstu do kształtów** (`Shape.setText`).
* **Używanie `ShapeType.OVAL` lub `ShapeType.PICTURE`** dla większej różnorodności wizualnej.
* **Eksportowanie dokumentu do PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

Śmiało eksperymentuj z różnymi kolorami, rozmiarami i transformacjami grup, aby dopasować je do własnych potrzeb raportowania lub generowania diagramów. Szczęśliwego kodowania!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z krok po kroku wyjaśnieniami, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Dodaj prostokąt i grupuj kształty w Javie](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [Jak tworzyć i wstawiać elipsy oraz prostokąty wewnątrz grupy kształtów w dokumencie Word przy użyciu Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Utwórz dokument Word w Javie – ukryj kształt i ustaw kolor wypełnienia](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}