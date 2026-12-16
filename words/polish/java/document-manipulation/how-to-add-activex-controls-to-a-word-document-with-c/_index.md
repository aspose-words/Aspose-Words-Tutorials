---
category: general
date: 2026-11-28
description: Dowiedz się, jak dodawać kontrolki ActiveX w C# — wstaw kontrolkę ActiveX,
  dodaj przycisk polecenia i zapisz dokument jako DOCX. Przewodnik krok po kroku po
  interaktywnych plikach Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: pl
lastmod: 2026-11-28
og_description: Jak dodać kontrolki ActiveX w C# — wstaw kontrolkę ActiveX, dodaj
  przycisk polecenia i zapisz dokument jako DOCX. Skorzystaj z tego kompletniego przewodnika
  po interaktywnych plikach Word.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Jak dodać kontrolki ActiveX do dokumentu Word w C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Jak dodać kontrolki ActiveX do dokumentu Word w C#
url: /pl/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak dodać kontrolki ActiveX do dokumentu Word przy użyciu C#

Jeśli potrzebujesz **how to add activex** do pliku Microsoft Word, ten przewodnik pokaże Ci dokładne kroki. Zobaczysz, jak wstawić kontrolkę ActiveX, dodać przycisk polecenia i w końcu **save document as docx** bez opuszczania IDE.

Dodanie interaktywnego przycisku do dokumentu Word jest częstym wymaganiem, gdy chcesz, aby użytkownicy uruchamiali makra lub zewnętrzne procesy bezpośrednio z pliku. W poniższych sekcjach omówimy wszystko, co potrzebne — w tym wymagania wstępne, pełną listę kodu oraz wskazówki dotyczące obsługi przypadków brzegowych.

## Wymagania wstępne

* .NET 6.0 lub nowszy (przykład działa z .NET Core i .NET Framework)
* Licencja na **Aspose.Words for .NET** (bezpłatna wersja próbna jest przeznaczona do oceny)
* Visual Studio 2022 lub dowolny edytor kompatybilny z C#
* Podstawowa znajomość C# oraz modelu obiektowego Worda

> **Pro tip:** Zainstaluj pakiet NuGet Aspose.Words za pomocą `dotnet add package Aspose.Words`, aby uniknąć ręcznego zarządzania plikami DLL.

## Krok 1: Skonfiguruj projekt i zaimportuj przestrzenie nazw

Utwórz nową aplikację konsolową i dodaj wymagane dyrektywy `using`. Ten krok przygotowuje środowisko do pracy z dokumentami Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Przestrzeń nazw `Aspose.Words` udostępnia klasy `Document`, `DocumentBuilder` i `Forms2OleControl`, które użyjemy do **insert activex control**.

## Krok 2: Utwórz pusty dokument Word

Pierwsza wykonywalna linia w poradniku tworzy nowy, pusty obiekt dokumentu. Obiekt ten reprezentuje cały plik `.docx` w pamięci.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Utworzenie nowego `Document` zapewnia, że żadne ukryte formatowanie nie zakłóci kontrolki ActiveX, którą dodamy później.

## Krok 3: Zainicjalizuj DocumentBuilder

`DocumentBuilder` jest płynnym API Aspose.Words do wstawiania treści. Inicjalizacja łączy builder z dokumentem, który właśnie utworzyliśmy.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Posiadanie buildera pozwala nam pozycjonować kursor, dodawać akapity i, co najważniejsze, **add interactive button** elementy.

## Krok 4: Wstaw przycisk polecenia ActiveX

Teraz faktycznie **add command button** — kontrolka ActiveX, która pojawia się jako przycisk klikalny w Wordzie. Metoda `InsertForms2OleControl` zwraca obiekt `Forms2OleControl`, który możemy skonfigurować.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Wartość wyliczeniowa `Forms2OleControlType.CommandButton` informuje Aspose.Words, aby utworzyć standardowy przycisk polecenia Windows. Jeśli potrzebujesz innej kontrolki (np. pola wyboru), zamień odpowiednio wyliczenie.

### Dlaczego używać Forms2OleControl?

* **Compatibility** – Kontrolki ActiveX są w pełni obsługiwane przez Microsoft Word w systemie Windows.
* **Interactivity** – Użytkownicy mogą kliknąć przycisk, aby uruchomić makro, otworzyć URL lub wykonać obiekt COM.
* **Portability** – Kontrolka jest przechowywana wewnątrz pakietu `.docx`, więc plik pozostaje pojedynczym, samodzielnym dokumentem.

## Krok 5: Skonfiguruj podpis przycisku

Przycisk bez tekstu jest mylący. Metoda `SetCaption` definiuje etykietę, którą widzi użytkownik końcowy.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Możesz także dostosować inne właściwości, takie jak rozmiar, czcionka czy nazwa makra. Dla szybkiej demonstracji wystarczy podpis „Click Me”.

## Krok 6: Zapisz dokument jako plik DOCX

Na koniec **save document as docx**. Metoda `Save` zapisuje reprezentację w pamięci na dysk, osadzając kontrolkę ActiveX w pliku.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Plik `ActiveXExample.docx` zawiera teraz interaktywny przycisk działający w Microsoft Word (tylko Windows). Otworzenie pliku w Wordzie wyświetli klikalny **add interactive button**.

> **Note:** Jeśli otworzysz wygenerowany plik na macOS lub w Office Online, kontrolka ActiveX będzie wyłączona, ponieważ te platformy nie obsługują ActiveX.

## Pełny, działający przykład

Łącząc wszystkie elementy, oto kompletny program, który możesz skopiować, wkleić i uruchomić:

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Oczekiwany wynik

Uruchomienie programu wypisuje:

```
Document created successfully: ActiveXExample.docx
```

Gdy otworzysz `ActiveXExample.docx` w Microsoft Word (Windows), zobaczysz przycisk oznaczony **Click Me**. Kliknięcie go nie robi nic domyślnie, ponieważ nie jest podłączone żadne makro, ale kontrolka jest w pełni funkcjonalna i może być później podłączona do makra VBA.

## Typowe warianty i przypadki brzegowe

| Scenario | How to handle it |
|----------|------------------|
| **Dodaj makro do przycisku** | Po wstawieniu kontrolki użyj modelu obiektowego Word (`Microsoft.Office.Interop.Word`), aby przypisać nazwę makra za pomocą `commandButton.MacroName = "MyMacro"` (wymaga interfejsu COM). |
| **Zmień rozmiar przycisku** | Wywołaj `commandButton.SetSize(width, height)`, gdzie szerokość i wysokość są mierzone w punktach. |
| **Wstaw inne typy ActiveX** | Zamień `Forms2OleControlType.CommandButton` na `Forms2OleControlType.CheckBox`, `ComboBox` itp. |
| **Docelowe platformy nie‑Windows** | ActiveX działa tylko na Windows; rozważ użycie kontrolek treści (`InsertContentControl`) dla interaktywności wieloplatformowej. |
| **Wiele przycisków w jednym dokumencie** | Powtórz kroki 3‑5 dla każdego przycisku, przesuwając kursor buildera w razie potrzeby (`builder.Writeln();`). |

## Pro tipy dla solidnej implementacji

* **Dispose objects** – Owiń `Document` i `DocumentBuilder` w instrukcje `using`, jeśli pracujesz w większej aplikacji, aby szybko zwolnić niezarządzane zasoby.
* **Version compatibility** – Aspose.Words 24.10+ w pełni obsługuje wstawianie ActiveX. Starsze wersje mogą wymagać innego wywołania API.
* **Testing** – Zawsze testuj wygenerowany DOCX w docelowej wersji Worda, ponieważ ustawienia zabezpieczeń mogą domyślnie blokować kontrolki ActiveX.
* **Security** – Jeśli rozpowszechniasz dokument zewnętrznie, podpisz makro (jeśli istnieje) i poinformuj użytkowników, że plik zawiera komponenty ActiveX.

## Podsumowanie

Teraz wiesz, **how to add activex** kontrolki do dokumentu Word przy użyciu C#. Poradnik obejmował tworzenie dokumentu, **insert activex control**, **add command button**, dostosowywanie podpisu przycisku oraz **save document as docx**. Dzięki kompletnemu, działającemu kodowi możesz rozpocząć budowanie interaktywnych plików Word dla narzędzi wewnętrznych, raportów lub formularzy wprowadzania danych.

### Kolejne kroki

* Zbadaj zdarzenia **add interactive button** poprzez połączenie z makrem VBA.
* Zamień przycisk polecenia na inne typy ActiveX, takie jak **insert activex control** → `Forms2OleControlType.CheckBox`.
* Połącz kontrolki ActiveX z kontrolkami treści **Aspose.Words**, aby uzyskać bogatsze doświadczenia użytkownika.
* Przejrzyj dokumentację Aspose.Words dotyczącą [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) w celu głębszej personalizacji.

Śmiało eksperymentuj z kodem, dostosuj go do własnego przepływu pracy i podziel się wynikami w komentarzach!

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak dodać kontrolkę ActiveX do Worda w C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Jak dodać przycisk polecenia programowo w dokumencie Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Utwórz dokument Word programowo i dodaj przycisk ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}