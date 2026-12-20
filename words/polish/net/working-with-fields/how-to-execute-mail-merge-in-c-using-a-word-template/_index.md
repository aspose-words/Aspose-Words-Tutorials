---
category: general
date: 2026-12-20
description: Szybko wykonaj scalanie korespondencji w C# – dowiedz się, jak wczytać
  szablon Worda, wypełnić go danymi i zautomatyzować scalanie w kilka minut.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: pl
lastmod: 2026-12-20
og_description: Wykonaj scalanie korespondencji w C#, aby wczytać szablon Worda, wypełnić
  go danymi i zautomatyzować proces scalania. Skorzystaj z przewodnika krok po kroku,
  aby uzyskać kompletną, gotową do uruchomienia wersję rozwiązania.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Wykonaj scalanie korespondencji w C# – wczytaj, wypełnij i zautomatyzuj
  szablon Word
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Jak wykonać scalanie korespondencji w C# przy użyciu szablonu Word
url: /pl/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wykonać scalanie korespondencji w C# przy użyciu szablonu Word

Jeśli potrzebujesz **wykonać scalanie korespondencji** w aplikacji .NET, ten przewodnik pokaże Ci, jak **wczytać szablon Word**, wypełnić go `DataTable` oraz **zautomatyzować scalanie Word** przy użyciu kilku linii kodu. Niezależnie od tego, czy generujesz spersonalizowane listy, faktury, czy certyfikaty, przedstawiony wzorzec działa dla każdego **dokumentu Word ze scalaniem korespondencji**.

Zakończysz tutorial gotowym, gotowym do uruchomienia programem, który tworzy scalony plik `.docx` z szablonu. Jedynymi wymaganiami są aktualny .NET SDK oraz biblioteka Aspose.Words for .NET.

## Czego się nauczysz

* Jak **bezpiecznie wczytać pliki szablonu Word**.  
* Jak **wypełnić pola szablonu Word** przy użyciu `DataTable`.  
* Jak **wykonać scalanie korespondencji** przy użyciu wbudowanego API `Document.MailMerge`.  
* Jak **zautomatyzować scalanie Word** dla przetwarzania wsadowego lub zaplanowanych zadań.  
* Wskazówki dotyczące obsługi przypadków brzegowych, takich jak brakujące pola lub duże zestawy danych.

### Wymagania wstępne

| Wymaganie | Powód |
|-------------|--------|
| .NET 6.0 lub nowszy | Zapewnia nowoczesne funkcje języka i długoterminowe wsparcie. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Dostarcza klasę `Document` oraz funkcjonalność scalania korespondencji. |
| Szablon Word (`template.docx`) zawierający pola scalania, takie jak `«FirstName»` i `«LastName»` | Źródło **dokumentu Word ze scalaniem korespondencji**. |
| Podstawowa znajomość C# | Konieczna do zrozumienia przepływu kodu. |

> **Pro tip:** Trzymaj szablon w folderze będącym częścią projektu i ustaw jego właściwość *Copy to Output Directory* na *Copy always*; zapewni to prawidłową ścieżkę zarówno w Visual Studio, jak i po publikacji.

## Wykonaj scalanie korespondencji z Aspose.Words

Sednem rozwiązania jest pięcioetapowy przepływ, który odzwierciedla poniższy fragment kodu. Każdy krok jest wyjaśniony, a na końcu znajduje się kompletny, uruchamialny program.

### Krok 1 – Wczytaj szablon Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Dlaczego to ważne*: Wczytanie szablonu tworzy w pamięci obiekt `Document`, który reprezentuje **dokument Word ze scalaniem korespondencji**. Jeśli plik nie zostanie znaleziony, Aspose.Words rzuca `FileNotFoundException`, dlatego użycie `Path.Combine` z `AppContext.BaseDirectory` zapewnia niezawodną ścieżkę.

### Krok 2 – Utwórz i wypełnij `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Dlaczego to ważne*: `DataTable` pełni rolę źródła danych dla operacji **wypełniania szablonu Word**. Nazwy kolumn muszą dokładnie odpowiadać nazwom pól scalania w szablonie; w przeciwnym razie pole pozostanie niezmienione w wyniku.

### Krok 3 – Wykonaj scalanie korespondencji

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Gdy **wykonujesz scalanie korespondencji**, Aspose.Words iteruje po każdym `DataRow`, zastępuje odpowiednie pola scalania i zapisuje wynik z powrotem do `doc`. Metoda rzuca `ArgumentException`, jeśli jakakolwiek nazwa kolumny nie istnieje w szablonie, co pomaga wykryć niezgodności na wczesnym etapie.

### Krok 4 – Zapisz scalony wynik

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Zapis dokumentu zapisuje wynik **zautomatyzowanego scalania Word** na dysku. Powstały plik zawiera jeden ciągły dokument ze wszystkimi wierszami scalonymi kolejno. Jeśli potrzebujesz osobnych plików dla każdego wiersza, możesz pętliować po wierszach i klonować szablon dla każdej iteracji (zobacz sekcję „Zaawansowany scenariusz” poniżej).

### Krok 5 – Zweryfikuj operację

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Komunikat w konsoli potwierdza, że scalanie zakończyło się sukcesem i podaje lokalizację pliku.

## Wczytywanie szablonu Word – najlepsze praktyki

* **Ścieżki bezwzględne vs. względne** – Używaj `Path.Combine(AppContext.BaseDirectory, "template.docx")` dla niezawodnego wdrożenia.  
* **Kodowanie** – Szablon musi być prawidłowym plikiem Open XML `.docx`. Pliki binarne `.doc` są również obsługiwane, ale mogą wymagać konwersji.  
* **Ochrona przed zapisem** – Jeśli szablon jest tylko do odczytu, Aspose.Words nadal go wczyta, ale upewnij się, że ścieżka wyjściowa wskazuje na lokalizację z prawami zapisu.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Wypełnianie szablonu Word danymi dynamicznymi

Poza prostym `DataTable`, możesz dostarczyć kolekcję zwykłych obiektów CLR. Aspose.Words automatycznie mapuje nazwy właściwości na pola scalania.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Takie podejście wydaje się bardziej naturalne, gdy Twoje dane pochodzą z ORM, takiego jak Entity Framework.

## Automatyzacja scalania Word dla zadań wsadowych

Gdy musisz generować tysiące spersonalizowanych listów nocą, opakuj logikę scalania w usługę w tle lub zaplanowaną funkcję Azure. Kluczowe punkty:

* **Ponowne użycie szablonu** – Wczytaj go raz, a następnie klonuj dla każdej iteracji, aby uniknąć wielokrotnego I/O.  
* **Strumieniowanie wyniku** – Użyj `MemoryStream`, aby uniknąć operacji dyskowych, gdy wynik jest od razu wysyłany e‑mailem lub do magazynu w chmurze.  
* **Obsługa brakujących pól** – Ustaw `doc.MailMerge.UseNonMergeFields = true`, aby pozostawić nieznane pola nietknięte, lub zaloguj je w celu późniejszej korekty.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Kompletny, uruchamialny przykład

Skopiuj poniższy kod do nowego projektu konsolowego `.NET 6`, dodaj pakiet NuGet `Aspose.Words` i umieść plik `template.docx` w katalogu głównym projektu.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Oczekiwany wynik**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Otwórz `merged.docx` – zobaczysz dwa listy, jeden dla **John Doe**, a drugi dla **Jane Smith**, przy czym pola scalania zostaną odpowiednio zastąpione.

## Częste pytania i obsługa przypadków brzegowych

| Pytanie | Odpowiedź |
|----------|--------|
| *Co zrobić, gdy w szablonie brakuje pola scalania?* | `doc.MailMerge.Execute` rzuca `ArgumentException`. Najpierw zweryfikuj nazwy kolumn lub ustaw `doc.MailMerge.UseNonMergeFields = true`, aby zignorować brakujące pola. |
| *Czy mogę scalać obrazy lub treść sformatowaną?* | Tak. Zaimplementuj `doc.MailMerge.FieldMergingCallback` i wywołaj `DocumentBuilder.InsertImage` wewnątrz callbacku. |
| *Jak wygenerować osobne pliki dla każdego wiersza?* | Przejdź przez `DataTable.Rows`, sklonuj oryginalny `Document` dla każdego wiersza, wykonaj scalanie dla tego jednego wiersza i wywołaj `Save` z unikalną nazwą pliku. |
| *Czy scalanie jest bezpieczne wątkowo?* | Klasa `Document` **nie** jest bezpieczna wątkowo. Utwórz osobną instancję `Document` dla każdego wątku lub zabezpiecz scalanie przy pomocy blokady (`lock`). |

## Podsumowanie

Teraz wiesz, jak **wykonać scalanie korespondencji** w C# poprzez wczytanie szablonu Word, wypełnienie go danymi oraz **zautomatyzować scalanie Word** zarówno w scenariuszach jednego dokumentu, jak i wsadowych. Od tego momentu możesz eksperymentować z własnymi callbackami dla obrazów, strumieniować wynik do usług chmurowych lub integrować logikę z pracownikami w tle w celu masowej generacji dokumentów. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują tematy ściśle powiązane, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne, działające przykłady kodu oraz szczegółowe wyjaśnienia, aby pomóc Ci opanować dodatkowe funkcje API i poznać alternatywne podejścia w własnych projektach.

- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Move To Merge Field In Word Document](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Insert Document At Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}