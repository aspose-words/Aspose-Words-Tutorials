---
category: general
date: 2026-12-01
description: Dowiedz się, jak grupować kształty w programie Word przy użyciu Aspose.Words
  C#. Ten przewodnik krok po kroku obejmuje tworzenie kształtów, grupowanie oraz zapisywanie
  dokumentu.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: pl
lastmod: 2026-12-01
og_description: Jak grupować kształty w Wordzie przy użyciu Aspose.Words C#. Skorzystaj
  z tego samouczka, aby tworzyć prostokąty, koła i grupować je programowo.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Jak grupować kształty w Wordzie przy użyciu Aspose.Words – kompletny przewodnik
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Jak grupować kształty w Wordzie przy użyciu Aspose.Words C#
url: /pl/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak grupować kształki w Wordzie przy użyciu Aspose.Words C#

Jeśli potrzebujesz **jak grupować kształki w Wordzie** w raporcie, ulotce lub dokumencie generowanym automatycznie, ten przewodnik dostarcza gotowe rozwiązanie. Korzystając z API Aspose.Words C# możesz tworzyć dowolne kombinacje prostokątów, elips lub własnych rysunków, a następnie połączyć je w jedną grupę, która zachowuje się jak pojedynczy obiekt.

Grupowanie kształków upraszcza pozycjonowanie, skalowanie i stosowanie wspólnego formatowania — dokładnie tak, jakbyś ręcznie zaznaczył wiele obiektów w interfejsie Worda. W kolejnych sekcjach przeprowadzimy Cię przez każdy krok, wyjaśnimy, dlaczego każde wywołanie ma znaczenie, i pokażemy kompletny, gotowy do uruchomienia kod.

Zobaczysz także, jak **funkcja grupowania kształków Aspose.Words** integruje się z **C# Word shape API**, jak używać **metody InsertGroupShape** oraz na co zwrócić uwagę w przypadkach brzegowych, takich jak zagnieżdżone grupy czy różne formaty dokumentów.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 (lub nowszy) zainstalowany – Aspose.Words obsługuje .NET Standard 2.0+.
* Ważną licencję Aspose.Words (lub darmowy klucz ewaluacyjny), aby uniknąć znaków wodnych.
* Visual Studio 2022 (lub dowolne IDE C#) do kompilacji i uruchomienia przykładu.
* Podstawową znajomość składni C# oraz modelu obiektowego Worda.

Nie są wymagane dodatkowe pakiety NuGet poza `Aspose.Words`.

## Krok 1: Utwórz projekt i zaimportuj przestrzenie nazw

Utwórz nowy projekt konsolowy i dodaj pakiet Aspose.Words:

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Następnie otwórz `Program.cs` i dodaj wymagane dyrektywy `using`:

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Te przestrzenie nazw udostępniają **C# Word shape API**, które pozwala budować, pozycjonować i grupować kształki.

## Krok 2: Utwórz pusty dokument i DocumentBuilder

`Document` reprezentuje plik Word, natomiast `DocumentBuilder` zapewnia płynny interfejs do wstawiania treści.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Dlaczego to ważne*: Builder śledzi punkt wstawiania, więc każdy dodany kształk pojawi się dokładnie tam, gdzie znajduje się kursor.

## Krok 3: Zdefiniuj poszczególne kształki

### 3.1 Kształk prostokątny

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Kształk koła (elipsa)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Dlaczego to ważne*: Ustawienie `Left` pozycjonuje koło względem początku prostokąta, co określa, jak oba kształki będą się nakładały po zgrupowaniu.

## Krok 4: Zgrupuj kształki razem

Aspose.Words udostępnia metodę `InsertGroupShape`, która przyjmuje tablicę obiektów `Shape` i zwraca nowy nadrzędny `Shape` zawierający je wszystkie.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Co robi grupa

* Wszystkie kształki potomne poruszają się razem, gdy przeciągniesz grupę w Wordzie.
* Skalowanie grupy proporcjonalnie zmienia rozmiar każdego elementu.
* Wciąż możesz uzyskać dostęp do poszczególnych elementów poprzez `group.GetChildNodes(NodeType.Shape, true)`, jeśli potrzebujesz bardziej szczegółowej kontroli.

## Krok 5: Zapisz dokument

Na koniec zapisz dokument na dysku. Możesz wybrać dowolny obsługiwany format (`.docx`, `.pdf`, `.html` itp.). Tutaj zapisujemy jako dokument Word:

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Po otwarciu `GroupShapeExample.docx` w Microsoft Word zobaczysz prostokąt z częściowo nakładającym się kołem, oba zamknięte w jednej grupie.

## Pełny, gotowy do uruchomienia przykład

Poniżej znajduje się kompletny program, który możesz skopiować, wkleić i uruchomić bez modyfikacji (poza licencją, jeśli ją posiadasz).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Oczekiwany wynik

Uruchomienie programu wypisuje wiersz potwierdzający, np.:

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

Otwarcie wygenerowanego pliku `.docx` pokazuje zgrupowane kształki dokładnie tak, jak opisano.

## Często zadawane pytania i obsługa przypadków brzegowych

| Pytanie | Odpowiedź |
|----------|--------|
| **Czy mogę grupować więcej niż dwa kształki?** | Tak. Przekaż dowolną liczbę obiektów `Shape` do `InsertGroupShape`. |
| **Co zrobić, jeśli potrzebuję zagnieżdżonych grup?** | Utwórz grupę, a następnie traktuj tę grupę jako kształk i przekaż ją do kolejnego wywołania `InsertGroupShape`. |
| **Czy grupa będzie działać w starszych wersjach Worda (np. Word 2003)?** | Aspose.Words zapisuje grupę zgodnie ze schematem Office Open XML, który jest obsługiwany od Word 2007+. W przypadku starszych plików `.doc` musisz najpierw przekonwertować dokument do nowszego formatu. |
| **Jak odgrupować programowo?** | Przejdź po `group.GetChildNodes(NodeType.Shape, true)`, wstaw każdy element z powrotem do dokumentu, a następnie usuń kształk grupy. |
| **Czy istnieje wpływ na wydajność przy wielu grupach?** | Samo grupowanie jest tanie; problemy wydajnościowe pojawiają się dopiero przy tysiącach kształków, wtedy warto rozważyć uproszczenie układu. |

## Profesjonalne wskazówki dla solidnego grupowania kształków

* **Ustaw `WrapType`** dla każdego kształka potomnego, jeśli po grupowaniu potrzebujesz określonego zachowania otaczającego tekstu.
* **Użyj `RelativeHorizontalPosition`** i `RelativeVerticalPosition`, aby grupa reagowała na marginesy strony lub kolumny.
* **Zastosuj przezroczyste wypełnienie** (`FillColor = System.Drawing.Color.Transparent`) dla grupy, jeśli nie chcesz, aby tło kolidowało z zawartością pod nią.
* **Licencja na wczesnym etapie**: wywołaj `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` przed utworzeniem jakiegokolwiek dokumentu, aby uniknąć znaków wodnych wersji ewaluacyjnej.

## Podsumowanie

W tym samouczku nauczyłeś się **jak grupować kształki w Wordzie** przy użyciu biblioteki Aspose.Words C#. Omówiliśmy tworzenie poszczególnych kształków, ich pozycjonowanie, użycie **metody InsertGroupShape** oraz zapis wyniku. Dzięki dostarczonemu kodowi możesz teraz automatyzować tworzenie złożonych diagramów, generować szablony firmowe lub budować dynamiczne raporty, które utrzymują powiązane grafiki razem.

Następnie zgłęb tematy pokrewne, takie jak **dodawanie tekstu do zgrupowanego kształka**, **stosowanie efektów animacji** czy **eksportowanie zgrupowanego dokumentu do PDF** — wszystko to możliwe przy użyciu tego samego **API grupowania kształków Aspose.Words**.

Miłego kodowania i zachęcamy do eksperymentowania z różnymi kształkami, kolorami i hierarchiami grup, aby dopasować je do swoich potrzeb automatyzacji dokumentów!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia w własnych projektach.

- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Group Shapes in Word with Aspose.Words – Complete C# Guide](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}