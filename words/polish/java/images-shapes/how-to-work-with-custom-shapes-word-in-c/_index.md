---
category: general
date: 2026-12-01
description: Dowiedz się, jak w C# używać niestandardowych kształtów w Wordzie, aby
  wstawiać prostokąt, grupować wiele kształtów i ukrywać kształt w dokumencie Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: pl
lastmod: 2026-12-01
og_description: Custom shapes word w C# pozwala wstawiać prostokątny kształt, grupować
  wiele kształtów i ukrywać kształt słowa przy użyciu kilku linii kodu.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Niestandardowe kształty w Wordzie w C# – wstawianie, grupowanie i ukrywanie
  kształtów
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Jak pracować z własnymi kształtami w Wordzie w C#
url: /pl/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak pracować z niestandardowymi kształtami w Wordzie w C#

Jeśli potrzebujesz pracować z niestandardowymi kształtami w pliku .docx, ten przewodnik pokaże Ci kompletny proces. Dowiesz się, jak wstawić prostokąt, grupować wiele kształtów oraz ukrywać kształt w Wordzie przy użyciu Aspose.Words for .NET.

Tworzenie i zarządzanie kształtami w dokumentach Word często wydaje się oddzielnym zadaniem interfejsu użytkownika, ale kontrola programistyczna zapewnia powtarzalne, zautomatyzowane wyniki. Ten tutorial obejmuje wszystko, czego potrzebujesz – od konfiguracji projektu po w pełni działający przykład.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 SDK lub nowszy zainstalowany  
* Visual Studio 2022 (lub dowolne IDE obsługujące .NET)  
* Licencję Aspose.Words for .NET (bezpłatna wersja próbna wystarczy do testów)  

Potrzebujesz także odwołania do pakietu NuGet `Aspose.Words`:

```bash
dotnet add package Aspose.Words
```

## Tworzenie niestandardowych kształtów w Wordzie przy użyciu C#

Pierwszym krokiem jest utworzenie nowego obiektu `Document` oraz `DocumentBuilder`. Builder udostępnia metody pozwalające umieszczać kształty w dowolnym miejscu dokumentu.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

Klasa `Document` reprezentuje cały plik .docx, natomiast `DocumentBuilder` działa jak kursor, który pozwala dodawać akapity, tabele i kształty.

## Wstawianie prostokątnego kształtu

Aby zademonstrować **wstawianie prostokątnego kształtu**, wywołaj `InsertShape` z parametrem `ShapeType.Rectangle`. Metoda przyjmuje typ kształtu oraz jego szerokość/wysokość w punktach (1 pt = 1/72 cala).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Prostokąt znajduje się teraz na bieżącej stronie. W razie potrzeby możesz go później przesunąć, modyfikując właściwości `Left` i `Top`.

## Wstawianie elipsy (opcjonalnie)

Częstym towarzyszem prostokąta jest elipsa. Dodanie elipsy odbywa się w ten sam sposób.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Oba kształty są niezależnymi obiektami, które możesz manipulować osobno.

## Grupowanie wielu kształtów

Gdy chcesz traktować kilka kształtów jako jedną jednostkę, **grupuj kształty** tworząc `GroupShape`. Grupa działa jak kontener; każda transformacja zastosowana do grupy wpływa na wszystkie znajdujące się w niej kształty.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

W tym momencie prostokąt i elipsa są **grupowane razem**. Możesz obracać, zmieniać rozmiar lub przesuwać całą grupę jako całość.

## Ukrywanie kształtu w Wordzie

Czasami potrzebny jest kształt, który istnieje w strukturze dokumentu, ale jest niewidoczny dla czytelnika. Właściwość `Hidden` realizuje **ukrywanie kształtu w Wordzie**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Gdy `Hidden` ma wartość `true`, kształt nie pojawia się w renderowanym dokumencie, ale pozostaje w XML. Jest to przydatne do przechowywania metadanych lub placeholderów, które później ujawnisz programowo.

## Zapis dokumentu zawierającego grupowane kształty

Na koniec zapisz dokument na dysku. Plik będzie zawierał ukrytą grupę, którą możesz zweryfikować, otwierając dokument w Microsoft Word i włączając opcję „Pokaż ukryty tekst” (Plik → Opcje → Wyświetlanie).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

Uruchomienie programu tworzy plik `GroupedShapes.docx` w folderze wyjściowym. Po otwarciu pliku nie widać żadnych kształtów, ponieważ grupa jest ukryta, ale XML wciąż odwołuje się do prostokąta i elipsy.

![Przykład niestandardowych kształtów w Wordzie](https://example.com/images/custom-shapes-word.png "Przykład niestandardowych kształtów w Wordzie")

*Zrzut ekranu ilustruje ukrytą grupę (widoczną tylko po włączeniu ukrytego tekstu).*

## Typowe warianty i przypadki brzegowe

### Dodawanie więcej niż dwóch kształtów

Możesz dodać dowolną liczbę kształtów do `GroupShape`. Wystarczy wywołać `groupShape.AppendChild` dla każdego nowego kształtu. Pamiętaj, że każdy element potomny musi być utworzony przy użyciu tej samej instancji `DocumentBuilder`; w przeciwnym razie otrzymasz `ArgumentException`.

### Zmiana widoczności po zapisaniu

Jeśli później musisz ujawnić ukryty kształt, wczytaj dokument, znajdź grupę i ustaw `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Pozycjonowanie kształtów względem tekstu

Domyślnie wstawiane kształty są zakotwione do akapitu, w którym znajduje się builder. Aby zakotwiczyć je do konkretnej strony lub marginesu, dostosuj właściwości `RelativeHorizontalPosition` i `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Kompatybilność ze starszymi wersjami Worda

Aspose.Words zapisuje nowoczesny format Open XML, który od Word 2007 wzwyż jest obsługiwany. Jeśli musisz wspierać Word 2003, zapisz dokument jako `.doc` zamiast `.docx`. API kształtów pozostaje takie samo.

## Praktyczne wskazówki

* **Pro tip:** Ustaw `Shape.WrapType = WrapType.None`, gdy chcesz, aby kształt unosił się nad tekstem bez wpływu na układ.  
* **Uwaga:** Dodanie do grupy kształtu, który już znajduje się w tej grupie, spowoduje wyrzucenie `InvalidOperationException`. Zawsze twórz nowy kształt przed dołączeniem.  
* **Uwaga dotycząca wydajności:** Grupowanie wielu kształtów może zwiększyć rozmiar pliku, ponieważ geometria każdego kształtu jest przechowywana osobno. Jeśli potrzebujesz jedynie wizualnego kompozytu, rozważ narysowanie jednego kształtu z złożoną ścieżką zamiast grupy.

## Pełny listing źródłowy

Poniżej znajduje się kompletny, gotowy do uruchomienia program. Skopiuj go do nowego projektu konsolowego, przywróć pakiet NuGet i uruchom.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

Uruchomienie programu generuje plik `GroupedShapes.docx`. Otworzenie go w Wordzie nie wyświetla żadnych widocznych kształtów, chyba że włączony jest ukryty tekst, co potwierdza, że **ukrywanie kształtu w Wordzie** działało zgodnie z oczekiwaniami.

## Podsumowanie

Teraz wiesz, jak używać **niestandardowych kształtów w Wordzie** w C# do wstawiania prostokątnego kształtu, **grupowania wielu kształtów** oraz **ukrywania kształtu w Wordzie** w razie potrzeby. Kompletny przykład demonstruje praktyczny przepływ pracy, który możesz dostosować do bardziej złożonych scenariuszy generowania dokumentów, takich jak dynamiczne diagramy, placeholdery na późniejsze dane czy interaktywne szablony.

**Kolejne kroki**

* Eksploruj inne typy kształtów, np. `ShapeType.Polygon` lub `ShapeType.Line`.  
* Łącz grupowane kształty z kontrolkami zawartości, aby tworzyć szablony wielokrotnego użytku.  
* Dowiedz się, jak eksportować dokument do PDF, zachowując właściwości kształtów.

Śmiało eksperymentuj z kodem, modyfikuj wymiary lub dodawaj tekst wewnątrz kształtów. Opanowanie niestandardowych kształtów w Wordzie otwiera drzwi do zaawansowanej automatyzacji, wykraczającej poza zwykły tekst. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Jak wstawić kształt i grupować wiele kształtów przy użyciu Aspose.Words DocumentBuilder w C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Tworzenie prostokątnego kształtu i grupowanie wielu kształtów w C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [Jak grupować kształty w Wordzie przy użyciu C# i Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}