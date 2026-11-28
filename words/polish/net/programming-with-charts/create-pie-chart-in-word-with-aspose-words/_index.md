---
category: general
date: 2026-11-28
description: Poznaj, jak tworzyć wykres kołowy w programie Word przy użyciu Aspose.Words,
  dodać linie prowadzące do wykresu oraz w pełni dostosować wykres w dokumencie Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create pie chart in word
- create chart in word document
- add leader lines to chart
language: pl
lastmod: 2026-11-28
og_description: Szybko utwórz wykres kołowy w Wordzie za pomocą Aspose.Words. Ten
  przewodnik pokazuje, jak dodać linie prowadzące do wykresu i dostosować wynik w
  dokumencie Word.
og_image_alt: Screenshot of a Word document containing a pie chart created with Aspose.Words
og_title: Utwórz wykres kołowy w Wordzie przy użyciu Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  headline: Create pie chart in Word with Aspose.Words
  type: TechArticle
- description: Learn how to create pie chart in Word using Aspose.Words, add leader
    lines to chart, and fully customize a chart in a Word document.
  name: Create pie chart in Word with Aspose.Words
  steps:
  - name: – Create a new blank document
    text: First, instantiate a `Document` object and a `DocumentBuilder`. The builder
      gives you a fluent API for inserting content.
  - name: – Insert the pie chart into the Word document
    text: Aspose.Words provides `InsertChart` which creates a chart of the requested
      type and size. Here we ask for a **Pie** chart that is 400 × 300 points.
  - name: – Access the chart’s data series
    text: A pie chart contains a single data series by default. You retrieve it through
      the `Series` collection, which allows you to modify slice behavior and label
      options.
  - name: – Customize the series – explode slices and add leader lines
    text: 'Now we apply three common customizations:'
  - name: – Save the document containing the chart
    text: Finally, write the document to disk. The file can be opened in Microsoft
      Word, Google Docs, or any compatible viewer.
  - name: Add data to the pie series
    text: 'By default the chart contains placeholder data. Replace it with real values:'
  - name: Change chart size dynamically
    text: 'If the document layout requires a different size, adjust the dimensions
      when you call `InsertChart`:'
  - name: Use a doughnut chart instead of a pie
    text: 'Switch the chart type and keep the same series customizations:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Chart
- Word automation
title: Utwórz wykres kołowy w Wordzie przy użyciu Aspose.Words
url: /pl/net/programming-with-charts/create-pie-chart-in-word-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tworzenie wykresu kołowego w Wordzie przy użyciu Aspose.Words

Jeśli potrzebujesz **utworzyć wykres kołowy w Wordzie**, ten przewodnik pokaże Ci dokładne kroki, aby wygenerować profesjonalnie wyglądający wykres bezpośrednio z C#. Dowiesz się także, jak **dodać linie prowadzące do wykresu**, co poprawia czytelność etykiet, oraz zobaczysz, jak osadzić wykres w dokumencie Word.

Generowanie wykresu w pliku Word często wydaje się procesem wieloetapowym, ale Aspose.Words upraszcza tę złożoność. Po zakończeniu tego samouczka będziesz w stanie **utworzyć wykres w dokumencie Word** programowo, dostosować jego wygląd i zapisać wynik jako plik .docx gotowy do dystrybucji.

## Wymagania wstępne

Zanim rozpoczniesz, upewnij się, że masz:

* .NET 6.0 (lub nowszy) zainstalowany – Aspose.Words obsługuje .NET Standard 2.0 i wyżej.
* Licencjonowaną kopię **Aspose.Words for .NET** (bezpłatna wersja próbna wystarczy do eksperymentów).
* Środowisko IDE, takie jak Visual Studio 2022 lub Visual Studio Code.

Nie są wymagane dodatkowe pakiety NuGet poza `Aspose.Words`.

## Jak utworzyć wykres kołowy w Wordzie

Podstawowy przepływ pracy składa się z czterech logicznych kroków: utworzenie dokumentu, wstawienie wykresu kołowego, sformatowanie serii danych oraz zapisanie pliku. Każdy krok opisano poniżej.

### Krok 1 – Utwórz nowy pusty dokument

Najpierw zainicjuj obiekt `Document` oraz `DocumentBuilder`. Builder zapewnia płynne API do wstawiania treści.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

// Initialize a new blank document
Document document = new Document();
DocumentBuilder builder = new DocumentBuilder(document);
```

*Dlaczego to ważne*: `Document` reprezentuje kontener, który będzie przechowywał wykres, natomiast `DocumentBuilder` śledzi punkt wstawiania. Rozpoczęcie od czystego dokumentu zapewnia, że wykres pojawi się na pierwszej stronie.

### Krok 2 – Wstaw wykres kołowy do dokumentu Word

Aspose.Words udostępnia metodę `InsertChart`, która tworzy wykres żądanego typu i rozmiaru. Tutaj prosimy o wykres **Pie** o wymiarach 400 × 300 punktów.

```csharp
// Insert a Pie chart with a width of 400 points and height of 300 points
Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);
```

*Dlaczego to ważne*: `InsertChart` automatycznie dodaje nowy akapit, umieszcza wykres w nim i zwraca obiekt `Chart`, który możesz dalej dostosowywać. Wykres staje się teraz częścią warstwy rysunkowej dokumentu Word.

### Krok 3 – Uzyskaj dostęp do serii danych wykresu

Wykres kołowy domyślnie zawiera jedną serię danych. Pobierasz ją za pośrednictwem kolekcji `Series`, co pozwala modyfikować zachowanie segmentów i opcje etykiet.

```csharp
// The first (and only) series holds the slice data
ChartSeries pieSeries = pieChart.Series[0];
```

*Dlaczego to ważne*: Obiekt `ChartSeries` udostępnia właściwości kontrolujące aspekty wizualne, takie jak eksplozja segmentów, rozmiar otworu w wykresie pierścieniowym oraz linie prowadzące. Dostosowanie tych właściwości pozwala dopasować wykres do stylu raportu.

### Krok 4 – Dostosuj serię – eksploduj segmenty i dodaj linie prowadzące

Teraz zastosujemy trzy typowe modyfikacje:

```csharp
// Explode each slice by 15 % for emphasis
pieSeries.PieSliceExplosion = 15;

// Set the doughnut hole size (ignored for a pure pie chart)
pieSeries.DoughnutHoleSize = 30;

// Show leader lines so that data‑label connectors are visible
pieSeries.ShowLeaderLines = true;
```

*Dlaczego to ważne*:  

* **Eksplodowanie segmentów** przyciąga uwagę do każdego fragmentu, co jest przydatne w prezentacjach.  
* **DoughnutHoleSize** ma znaczenie tylko dla wykresów pierścieniowych, ale właściwość jest zachowana dla kompletności.  
* **ShowLeaderLines** (krok **dodaj linie prowadzące do wykresu**) sprawia, że linie etykiet są widoczne, zapobiegając nakładaniu się etykiet przy długich opisach.

### Krok 5 – Zapisz dokument zawierający wykres

Na koniec zapisz dokument na dysku. Plik może być otwarty w Microsoft Word, Google Docs lub dowolnym kompatybilnym podglądzie.

```csharp
// Save the .docx file – adjust the path as needed
document.Save("PieChart.docx");
```

Po otwarciu `PieChart.docx` zobaczysz wykres kołowy z eksplodowanymi segmentami oraz wyraźnymi liniami prowadzącymi łączącymi każdą etykietę z jej segmentem.

## Tworzenie wykresu w dokumencie Word – scenariusze alternatywne

Poniżej kilka wariantów, które możesz napotkać przy **tworzeniu wykresu w dokumencie Word** dla różnych potrzeb biznesowych.

### Dodaj dane do serii kołowej

Domyślnie wykres zawiera dane zastępcze. Zastąp je rzeczywistymi wartościami:

```csharp
pieSeries.DataLabelCollection.ShowValue = true; // show numeric values
pieSeries.DataLabelCollection.ShowCategoryName = true; // show slice names

// Example data: 40 % Apples, 30 % Bananas, 30 % Cherries
pieSeries.Add(40, "Apples");
pieSeries.Add(30, "Bananas");
pieSeries.Add(30, "Cherries");
```

### Zmieniaj rozmiar wykresu dynamicznie

Jeśli układ dokumentu wymaga innego rozmiaru, dostosuj wymiary przy wywołaniu `InsertChart`:

```csharp
Chart largeChart = builder.InsertChart(ChartType.Pie, 600, 400);
```

### Użyj wykresu pierścieniowego zamiast kołowego

Zmień typ wykresu i zachowaj te same dostosowania serii:

```csharp
Chart doughnut = builder.InsertChart(ChartType.Doughnut, 400, 300);
ChartSeries doughnutSeries = doughnut.Series[0];
doughnutSeries.DoughnutHoleSize = 40; // visible for doughnut
doughnutSeries.ShowLeaderLines = true;
```

Choć głównym tematem tego samouczka jest **tworzenie wykresu kołowego w Wordzie**, ten sam schemat działa dla innych typów wykresów obsługiwanych przez Aspose.Words.

## Oczekiwany wynik

Uruchomienie pełnego programu generuje plik `PieChart.docx`. Po otwarciu pliku zobaczysz:

* Jedną stronę zawierającą wyśrodkowany wykres kołowy.
* Każdy segment eksplodowany na zewnątrz o 15 %.
* Linie prowadzące narysowane od każdej etykiety danych do jej segmentu.
* Brak otworu pierścieniowego (ponieważ typ wykresu to Pie).

Wizualny rezultat spełnia typowe standardy raportów biznesowych i może być kopiowany, skalowany lub dalej stylizowany w Wordzie.

## Pełny kod źródłowy

Poniżej znajduje się kompletny, gotowy do uruchomienia przykład, który obejmuje wszystkie opisane wyżej kroki.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing.Charts;

class Program
{
    static void Main()
    {
        // 1️⃣ Create a new blank document and a DocumentBuilder
        Document document = new Document();
        DocumentBuilder builder = new DocumentBuilder(document);

        // 2️⃣ Insert a Pie chart with the desired size
        Chart pieChart = builder.InsertChart(ChartType.Pie, 400, 300);

        // 3️⃣ Access the first series of the chart (the data series)
        ChartSeries pieSeries = pieChart.Series[0];

        // 4️⃣ Apply formatting to the series
        pieSeries.PieSliceExplosion = 15;   // explode each slice by 15 %
        pieSeries.DoughnutHoleSize = 30;    // ignored for Pie, kept for completeness
        pieSeries.ShowLeaderLines = true;   // **add leader lines to chart**

        // Optional: replace placeholder data with real values
        pieSeries.DataLabelCollection.ShowCategoryName = true;
        pieSeries.DataLabelCollection.ShowValue = true;
        pieSeries.Clear();
        pieSeries.Add(40, "Apples");
        pieSeries.Add(30, "Bananas");
        pieSeries.Add(30, "Cherries");

        // 5️⃣ Save the document containing the chart
        document.Save("PieChart.docx");
    }
}
```

> **Wskazówka:** Jeśli napotkasz wyjątek licencyjny, upewnij się, że zastosowałeś licencję Aspose.Words przed utworzeniem obiektu `Document`:

```csharp
License lic = new License();
lic.SetLicense("Aspose.Words.lic");
```

## Podsumowanie

Teraz wiesz, jak **utworzyć wykres kołowy w Wordzie** programowo przy użyciu Aspose.Words, jak **dodać linie prowadzące do wykresu** oraz jak osadzić wynik w dokumencie Word. To samo podejście pozwala **tworzyć wykres w dokumencie Word** dla innych typów wykresów, modyfikować dane i precyzyjnie dostrajać właściwości wizualne.

Od tego momentu możesz eksplorować:

* Dodawanie tytułów i


## Co powinieneś nauczyć się dalej?


Poniższe samouczki obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu wraz z krok po kroku wyjaśnieniami, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak utworzyć wykres kołowy w dokumencie Word przy użyciu Aspose.Words](/words/english/net/programming-with-charts/how-to-create-pie-chart-in-a-word-document-with-aspose-words/)
- [Utwórz wykres kołowy w dokumencie Word przy użyciu Aspose.Words](/words/english/net/programming-with-charts/create-pie-chart-word-document-with-aspose-words/)
- [Jak dodać wykres kołowy do dokumentu Word przy użyciu Javy](/words/english/java/using-document-elements/how-to-add-a-pie-chart-to-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}