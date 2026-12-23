---
category: general
date: 2026-12-20
description: Jak utworzyć wykres kołowy w programie Word przy użyciu Javy. Postępuj
  zgodnie z tym przewodnikiem krok po kroku, aby wstawić i sformatować wykres kołowy
  przy użyciu Aspose.Words, w tym oddzielenie wycinka.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: pl
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Create a pie chart in Word with Java – step‑by‑step guide
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Jak stworzyć wykres kołowy w Wordzie przy użyciu Javy
url: /pl/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak utworzyć wykres kołowy w Wordzie przy użyciu Javy

Tworzenie wykresu kołowego w Wordzie przy użyciu Javy jest powszechnym wymaganiem, gdy generujesz raporty lub pulpity nawigacyjne programowo. W tym samouczku nauczysz się, jak wstawić wykres kołowy do dokumentu Word przy użyciu **Aspose.Words for Java**, sformatować go oraz podkreślić wycinek, ustawiając odległość jego wybuchu.

Uzyskasz plik `.docx` zawierający w pełni stylizowany wykres kołowy, gotowy do otwarcia w Microsoft Word lub dowolnym kompatybilnym przeglądarce. Po uruchomieniu kodu nie jest potrzebna ręczna edycja. Poradnik zakłada, że masz podstawową wiedzę o Javie oraz zainstalowaną najnowszą wersję Aspose.Words (24.10 lub nowszą).

## Czego będziesz potrzebować

* Java 17 (lub dowolny obsługiwany JDK)
* Aspose.Words for Java 24.10+ – metoda `setExplosion` została dodana w tym wydaniu
* IDE lub narzędzie budujące (Maven/Gradle) do zarządzania plikiem JAR Aspose.Words
* Uprawnienia zapisu do katalogu wyjściowego, w którym zostanie zapisany plik Word

## Krok 1: Konfiguracja Aspose.Words dla Javy

Dodaj zależność Aspose.Words do swojego projektu. Jeśli używasz Maven, umieść następujący fragment w `pom.xml`:

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Dla Gradle, dodaj:

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Po dodaniu biblioteki do classpath, możesz zaimportować wymagane klasy:

```java
import com.aspose.words.*;
```

> **Wskazówka:** Trzymaj plik JAR Aspose.Words na classpath w czasie wykonywania; w przeciwnym razie klasy `DocumentBuilder` i `Chart` nie zostaną znalezione.

## Krok 2: Utwórz pusty dokument Word

Obiekt `Document` reprezentuje cały pakiet `.docx`. Rozpoczęcie od pustego dokumentu daje pełną kontrolę nad dodawaną treścią.

```java
// Create a new blank document
Document document = new Document();
```

Konstruktor `Document` tworzy w‑pamieci reprezentację pliku Word. W tym momencie nie odbywa się żadne I/O plików, więc operacja jest szybka i bezpieczna.

## Krok 3: Uzyskaj DocumentBuilder do dodawania treści

`DocumentBuilder` jest głównym API do wstawiania tekstu, tabel i wykresów. Działa jak kursor przemieszczający się po dokumencie.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Builder jest automatycznie ustawiony na początku pierwszej sekcji, gotowy do kolejnego polecenia wstawiania.

## Krok 4: Wstaw wykres kołowy o określonym rozmiarze

Aspose.Words udostępnia metodę `insertChart`, która tworzy wykres żądanego `ChartType`. Metoda zwraca obiekt `Chart`, który możesz dalej dostosowywać.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Dlaczego taki rozmiar?* Szerokość 400 pt (~5,5 cala) i wysokość 300 pt (~4,2 cala) tworzą wykres, który wygodnie mieści się na standardowej stronie A4 lub Letter bez konieczności dodatkowego skalowania.

## Krok 5: Podkreśl wycinek, ustawiając odległość jego wybuchu

Właściwość `Explosion` odciąga wycinek od środka koła, przyciągając wzrok czytelnika do tego segmentu. Funkcja ta została wprowadzona w Aspose.Words 24.10, więc upewnij się, że używasz tej wersji lub nowszej.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Jak to działa:* `getSeries()` zwraca kolekcję serii danych; wykres kołowy zazwyczaj ma jedną serię. `setExplosion(15)` przesuwa wycinek o 15 pt na zewnątrz, tworząc wizualne wyróżnienie.

### Dodatkowe opcje formatowania (opcjonalnie)

Możesz dalej dostosować wykres, uzyskując dostęp do jego obiektów `ChartData` i `ChartTitle`:

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Te wywołania nie są wymagane w podstawowym scenariuszu „jak utworzyć wykres kołowy w Wordzie”, ale pokazują elastyczność **API wykresów w dokumentach Word**.

## Krok 6: Zapisz dokument zawierający sformatowany wykres kołowy

Na koniec zapisz dokument na dysku. Wybierz lokalizację, do której Twój proces Java może zapisywać.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Gdy otworzysz `PieChart.docx` w Microsoft Word, zobaczysz wykres kołowy z pierwszym wycinkiem wybuchniętym o 15 pt, tytułem oraz etykietami danych, jeśli je dodałeś.

## Zweryfikuj wynik

1. Otwórz wygenerowany plik w Wordzie.
2. Potwierdź, że wykres pojawia się w oczekiwanym rozmiarze (≈5,5 × 4,2 cala).
3. Sprawdź, czy pierwszy wycinek jest widocznie oddzielony od pozostałych (efekt wybuchu).
4. Jeśli dodałeś tytuł lub etykiety danych, zweryfikuj, że wyświetlają się poprawnie.

Jeśli wykres jest nieobecny lub wycinek nie został wybuchnięty, sprawdź ponownie, czy używasz Aspose.Words 24.10+ i czy wywołanie `setExplosion` jest wykonywane po utworzeniu wykresu.

## Typowe pułapki i jak ich uniknąć

| Problem | Dlaczego się pojawia | Rozwiązanie |
|---------|----------------------|-------------|
| `NoSuchMethodError` dla `setExplosion` | Używanie starszej wersji Aspose.Words | Zaktualizuj do 24.10 lub nowszej |
| Wykres jest pusty | Nie dodano serii danych lub seria jest pusta | Wypełnij serię przynajmniej jednym punktem danych przed wywołaniem `setExplosion` |
| Plik nie znaleziony przy zapisie | Katalog wyjściowy nie istnieje lub brak uprawnień do zapisu | Utwórz katalog (`new File("output").mkdirs()`) lub wybierz ścieżkę z prawem zapisu |
| Rozmiar wykresu jest za duży dla strony | Szerokość/wysokość przekracza marginesy strony | Zmniejsz wymiary (np. 350 × 250 pt) lub dostosuj marginesy strony |

## Pełny, działający przykład



## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wybuchnąć wycinek koła w Javie – samouczek wykresów Aspose.Words](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [Jak utworzyć wykres kołowy w Wordzie i zapisać docx jako PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [Jak wstawić wykres kołowy do dokumentu Word przy użyciu Javy](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}