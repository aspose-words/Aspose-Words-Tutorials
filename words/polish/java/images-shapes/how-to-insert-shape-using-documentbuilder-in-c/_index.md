---
category: general
date: 2026-11-28
description: Wstaw kształt przy użyciu DocumentBuilder w C#, aby utworzyć grupowane
  kształty w pliku DOCX. Postępuj zgodnie z tym szczegółowym przewodnikiem Aspose.Words
  z pełnym kodem.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: pl
lastmod: 2026-11-28
og_description: Wstaw kształt przy użyciu DocumentBuilder w C#, aby tworzyć grupowane
  prostokątne kształty w pliku DOCX. Poznaj pełny kod, dlaczego każdy krok ma znaczenie
  i jak go rozbudować.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Wstawianie kształtu przy użyciu DocumentBuilder w C# – kompletny przewodnik
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Jak wstawić kształt przy użyciu DocumentBuilder w C#
url: /pl/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wstawić kształt przy użyciu DocumentBuilder w C#

Jeśli potrzebujesz **wstawić kształt przy użyciu DocumentBuilder** w pliku .docx, ten samouczek pokaże Ci dokładnie, jak to zrobić z Aspose.Words for .NET. Niezależnie od tego, czy generujesz kontrakty, raporty, czy własne diagramy, nauczysz się tworzyć grupowy kształt, dodać prostokąt i zapisać wynik — wszystko w kilku zwięzłych linijkach C#.

Praca z kształtami staje się prosta, gdy zrozumiesz zależność pomiędzy **DocumentBuilder**, **GroupShape** i poszczególnymi obiektami **Rectangle shape**. Po zakończeniu tego przewodnika będziesz mieć gotowy fragment kodu, zrozumiesz, dlaczego każde wywołanie jest potrzebne, i będziesz gotowy dostosować wzorzec do innych typów kształtów.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 (lub nowszy) zainstalowany.
* Ważną licencję Aspose.Words for .NET lub tymczasową licencję ewaluacyjną.
* Podstawową znajomość C# i Visual Studio (lub dowolnego wybranego IDE).

Nie są wymagane dodatkowe pakiety NuGet poza `Aspose.Words`.

## Co obejmuje samouczek

* Tworzenie pustego `Document` i `DocumentBuilder`.
* Wstawianie **group shape**, który działa jako kontener.
* Dodawanie **rectangle shape** do kontenera.
* Zapisywanie dokumentu na dysku.
* Rozszerzanie wzorca na inne typy kształtów.

Zobaczysz kompletny, gotowy do uruchomienia program oraz krótką dyskusję na temat celu każdego kroku.

## Krok 1: Konfiguracja projektu i import przestrzeni nazw

Utwórz nowy projekt konsolowy i dodaj odwołanie do Aspose.Words:

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

W pliku `Program.cs` zaimportuj wymagane przestrzenie nazw:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Te przestrzenie nazw dają dostęp do `Document`, `DocumentBuilder` oraz klas związanych z kształtami potrzebnych do **C# shape insertion**.

## Krok 2: Inicjalizacja dokumentu i DocumentBuilder

Pierwszą rzeczą, którą robisz, gdy chcesz **wstawić kształt przy użyciu DocumentBuilder**, jest utworzenie pustego `Document` i podłączenie do niego `DocumentBuilder`. Builder udostępnia płynne metody dodawania treści, w tym kształtów.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Dlaczego to ważne*: `Document` reprezentuje cały plik Word w pamięci. `DocumentBuilder` jest głównym API do wypełniania tego dokumentu. Bez buildera nie możesz wywołać `InsertShape` ani `InsertGroupShape`.

## Krok 3: Wstawienie grupowego kształtu jako kontenera

**Group shape** grupuje wiele obiektów rysunkowych, tak aby poruszały się i skalowały razem. Jest to przydatne przy diagramach złożonych lub gdy chcesz traktować kilka kształtów jako jedną jednostkę.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` zwraca obiekt `GroupShape` umieszczony w bieżącej pozycji kursora. Później możesz dostosować jego rozmiar, pozycję lub obrót.

## Krok 4: Wstawienie prostokąta i dodanie go do grupy

Teraz dodajemy **rectangle shape** — jeden z najczęściej używanych typów kształtów. Możesz zamienić `ShapeType.RECTANGLE` na dowolny inny `ShapeType` (np. `ELLIPSE`, `POLYLINE`), aby utworzyć różne grafiki.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Dlaczego używamy `AppendChild`*: Prostokąt jest tworzony w głównej historii dokumentu, ale chcemy, aby należał do grupy. `AppendChild` przenosi prostokąt do wewnętrznej kolekcji grupy, zapewniając dziedziczenie transformacji grupy.

Możesz także ustawić kolor wypełnienia, styl linii lub tekst wewnątrz prostokąta:

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Te opcjonalne ustawienia ilustrują, jak dostosować wygląd kształtu.

## Krok 5: Zapisanie dokumentu

Na koniec zapisujemy dokument na dysku. Metoda `Save` automatycznie zapisuje plik DOCX, włączając wszystkie grupowane kształty.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Po otwarciu wygenerowanego pliku w Microsoft Word zobaczysz pojedynczy grupowy obiekt zawierający jasno niebieski prostokąt oznaczony „Demo”.

## Pełny, gotowy do uruchomienia przykład

Poniżej znajduje się kompletny program, który możesz skopiować, wkleić i uruchomić. Zawiera wszystkie powyższe kroki oraz kilka pomocnych komentarzy.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Oczekiwany wynik

Uruchomienie programu tworzy plik `GroupShape.docx`. Po otwarciu pliku zobaczysz:

* Jeden **group shape** zawierający jeden **rectangle shape**.
* Prostokąt o wymiarach 100 pt × 50 pt, wypełniony jasnoniebieskim kolorem, z ciemnoniebieską obwódką i tekstem „Demo”.
* Grupę można zaznaczyć jako całość i zmienić jej rozmiar lub obrót, co wpłynie jednolicie na prostokąt.

## Rozszerzanie wzorca

### Dodawanie kolejnych kształtów

Możesz dołączyć dodatkowe kształty (np. `ShapeType.Ellipse`) do tej samej `GroupShape`:

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Zmiana położenia grupy

Po dodaniu wszystkich kształtów podrzędnych możesz chcieć przesunąć całą grupę:

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Użycie innych typów kształtów

Aspose.Words obsługuje wiele wartości `ShapeType`, takich jak `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Zamień `ShapeType.Rectangle` na dowolny inny członek wyliczenia, aby uzyskać różne wizualizacje.

## Typowe problemy i wskazówki profesjonalne

| Problem | Dlaczego się pojawia | Rozwiązanie |
|---------|----------------------|-------------|
| Kształty pojawiają się na niewłaściwej stronie | Kursor buildera został przeniesiony przed wstawieniem grupy | Wywołaj `builder.MoveToDocumentEnd()` lub ustaw `builder.CurrentParagraph` przed `InsertGroupShape`. |
| Grupa nie zawiera kształtu | Wywołałeś `InsertShape` po grupie, ale pominąłeś `AppendChild` | Zawsze używaj `groupShape.AppendChild(shape)`, aby dołączyć kształt do grupy. |
| Zapisany plik jest uszkodzony | Brak licencji powoduje znaki wodne ewaluacji, które obcinają plik | Zastosuj ważną licencję (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Zakończenie

Teraz wiesz, jak **wstawić kształt przy użyciu DocumentBuilder**, aby tworzyć grupowane grafiki w dokumencie Word przy użyciu C#. Pełne rozwiązanie tworzy `GroupShape`, dodaje `Rectangle shape`, dostosowuje jego wygląd i zapisuje plik. Od tego momentu możesz eksperymentować z innymi typami kształtów, wieloma grupami lub dynamicznym pozycjonowaniem, aby dopasować je do swoich potrzeb generowania dokumentów.

---

*Kolejne kroki*: Poznaj transformacje **group shape** (obrót, skalowanie), osadź **pictures** w grupach lub generuj diagramy w stylu flow‑chart, łącząc kilka kształtów. Wszystko to opiera się na tych samych podstawach **Aspose.Words DocumentBuilder**, które zostały tutaj przedstawione.


## Co powinieneś nauczyć się dalej?


Poniższe samouczki dotyczą ściśle powiązanych tematów, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkryć alternatywne podejścia w własnych projektach.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create Group Shape in Word Document Using Aspose.Words for .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insert Content Using DocumentBuilder in Aspose.Words for .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}