---
category: general
date: 2026-11-28
description: Jak wykonać scalanie korespondencji dokumentu przy użyciu Aspose.Words,
  szybko tworzyć scalone pliki, zamieniać symbole zastępcze i dzielić sekcje docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: pl
lastmod: 2026-11-28
og_description: Jak wykonać scalanie korespondencji dokumentu przy użyciu Aspose.Words,
  utworzyć scalony dokument, zamienić symbole zastępcze i efektywnie podzielić pliki
  docx.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Jak wykonać scalanie korespondencji dokumentu przy użyciu Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Jak wykonać scalanie korespondencji dokumentu przy użyciu Aspose.Words
url: /pl/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wykonać scalanie korespondencji dokumentu z Aspose.Words

Jeśli potrzebujesz **jak wykonać scalanie korespondencji** danych w szablonie Word, ten przewodnik pokaże Ci kompletną, end‑to‑end rozwiązanie. Nauczysz się, jak tworzyć scalone pliki dokumentów, zastępować masowe znaczniki oraz dzielić duży plik DOCX według nagłówków — wszystko przy użyciu Aspose.Words LowCode API.

Samouczek obejmuje trzy rzeczywiste zadania:

1. Scalanie korespondencji prostej tablicy obiektów do szablonu.  
2. Wykonanie masowej zamiany znaczników w scalonym pliku.  
3. Podzielenie dużego pliku DOCX na osobne pliki w oparciu o poziomy nagłówków.  

Nie wymaga się zewnętrznych narzędzi; jedynym wymogiem jest środowisko programistyczne .NET (Visual Studio 2022 lub nowsze) oraz licencja Aspose.Words for .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Jak wykonać scalanie korespondencji dokumentu z Aspose.Words

Scalanie korespondencji wstawia wiersze danych do wcześniej zdefiniowanych pól scalania w szablonie Word. Klasa LowCode `MailMerger` abstrahuje obsługę niskopoziomowego OpenXML, dzięki czemu możesz skupić się na danych.

### Krok 1 – Przygotowanie źródła danych

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Dlaczego to ważne:** Nazwy właściwości (`Name`, `Age`) mapują bezpośrednio na pola scalania takie jak `{{Name}}` i `{{Age}}` w `Template.docx`. Jeśli pole jest nieobecne, Aspose.Words pozostawia znacznik niezmieniony, co pomaga szybko wykryć niezgodności.

### Krok 2 – Wykonanie scalania korespondencji

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Wynik:** `Result.docx` zawiera teraz osobną stronę dla każdej osoby, a pola scalania zostały zastąpione odpowiednimi wartościami.

#### Porada
Jeśli Twój szablon zawiera powtarzające się sekcje (np. wiersz tabeli), umieść pola scalania wewnątrz **powtarzalnego kontrolera zawartości**. Aspose.Words automatycznie rozszerza kontroler dla każdego wiersza danych.

---

## Jak utworzyć scalony dokument z masową zamianą znaczników

Po scalaniu korespondencji możesz potrzebować wstrzyknąć wartości obowiązujące w całej firmie (adres URL logo, nazwę firmy itp.), które nie są częścią źródła danych. Klasa `Replacer` obsługuje masową zamianę znaczników efektywnie.

### Krok 3 – Definiowanie mapowań znaczników

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Dlaczego używać słownika:** Zapewnia czas wyszukiwania O(1) dla każdego znacznika, co sprawia, że przetwarzanie zamiany jest liniowe względem rozmiaru dokumentu.

### Krok 4 – Uruchomienie zamieniacza

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Wynik:** `Replaced.docx` zawiera nazwę firmy i adres URL logo w każdym wystąpieniu `{{Company}}` i `{{LogoUrl}}`.

#### Typowy problem
Znaczniki muszą być **dokładnie** takie, jak występują w dokumencie, włącznie z nawiasami klamrowymi i uwzględnieniem wielkości liter. Niepasujący klucz pozostawia znacznik niezmieniony, bez żadnego ostrzeżenia.

---

## Jak podzielić pliki docx według nagłówków przy użyciu Aspose.Words

Duże umowy lub raporty są często organizowane przy użyciu stylów nagłówków (Heading 1, Heading 2, …). Podzielenie takiego dokumentu na poszczególne sekcje upraszcza dalsze przetwarzanie.

### Krok 5 – Wywołanie podziału

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **Co się dzieje:** API skanuje plik źródłowy w poszukiwaniu akapitów nagłówków. Dla każdego nagłówka tworzy nowy plik DOCX, który zaczyna się od tego nagłówka i zawiera całą następującą treść aż do kolejnego nagłówka tego samego poziomu.

#### Obsługa przypadków brzegowych
* **Zagnieżdżone nagłówki:** Jeśli masz Heading 2 pod Heading 1, podział tworzy osobne pliki dla każdego Heading 2, zachowując hierarchię wewnątrz każdego pliku.
* **Puste sekcje:** Podział pomija nagłówki, które nie mają po nich żadnej treści, zapobiegając tworzeniu plików o zerowym rozmiarze.

---

## Jak używać Aspose.Words LowCode API w rzeczywistym projekcie

Poniżej znajduje się minimalna, **uruchamialna** aplikacja konsolowa, która łączy trzy kroki. Skopiuj kod do nowego projektu konsolowego .NET 6, zamień `YOUR_DIRECTORY` na ścieżkę bezwzględną lub względną i uruchom.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Oczekiwany wynik**

```
All operations completed successfully.
```

Konsola potwierdza, że trzy operacje zakończyły się bez wyjątków. Otwórz folder `Docs`, aby zweryfikować:

* `Result.docx` – tylko scalone dane.  
* `Replaced.docx` – scalone dane + znaczniki firmy.  
* `SplitOutput\*.docx` – jeden plik na każdy nagłówek z `LargeDocument.docx`.

---

## Podsumowanie

Teraz wiesz **jak wykonać scalanie korespondencji** danych przy użyciu Aspose.Words, **tworzyć scalone dokumenty**, zastępować masowe znaczniki oraz **jak podzielić pliki docx** według nagłówków. API LowCode usuwa szablonowy kod OpenXML, jednocześnie zachowując czytelność i łatwość utrzymania kodu.

**Kolejne kroki**

* Zbadaj **jak używać aspose** do zaawansowanych funkcji, takich jak pola warunkowe, wstawianie obrazów lub konwersja do PDF.  
* Połącz podział z usługą w tle, aby automatycznie przetwarzać przychodzące umowy.  
* Eksperymentuj z własnymi źródłami danych (np. `DataTable` lub JSON), aby rozszerzyć scenariusze **tworzenia scalonych dokumentów**.

Śmiało dostosuj przykład do własnych szablonów, modeli danych i struktury folderów. Powodzenia w automatyzacji!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i poznać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak zastąpić znaczniki w plikach docx przy użyciu Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [Jak wykonać scalanie korespondencji i konwersję DOCX do PDF w C# – Kompletny przewodnik Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Jak scalić wiele plików DOCX przy użyciu Aspose.Words dla Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}