---
category: general
date: 2026-11-28
description: Dowiedz się, jak wstawić przycisk polecenia ActiveX w dokumencie Word
  przy użyciu C#. Dodaj przycisk polecenia, ustaw etykietę przycisku i wygeneruj interaktywny
  przycisk za pomocą Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: pl
lastmod: 2026-11-28
og_description: Jak wstawić przycisk polecenia ActiveX w dokumencie Word przy użyciu
  C#. Postępuj zgodnie z instrukcją krok po kroku, aby dodać przycisk, ustawić jego
  etykietę i stworzyć interaktywny przycisk.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Jak wstawić przycisk ActiveX w dokumencie Word (C#) – kompletny przewodnik
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Jak wstawić przycisk ActiveX w dokumencie Word (C#)
url: /pl/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Jak wstawić przycisk ActiveX w dokumencie Word (C#)

Jeśli potrzebujesz wiedzieć **jak wstawić ActiveX** kontrolki do pliku Word, ten przewodnik pokazuje dokładne kroki z Aspose.Words dla .NET. **Dodasz przycisk polecenia**, **ustawisz podpis przycisku** i **wygenerujesz interaktywny przycisk**, który działa po otwarciu dokumentu.

Tworzenie interaktywnego przycisku w dokumencie Word jest przydatne w formularzach, szablonach lub w każdej sytuacji, w której użytkownicy muszą uruchomić makro lub zewnętrzną akcję. Poniższe sekcje przeprowadzą Cię przez wszystkie szczegóły, od konfiguracji projektu po testowanie finalnego pliku *.docx*.

## Wymagania wstępne

- .NET 6.0 SDK lub nowszy zainstalowany  
- Visual Studio 2022 (lub dowolne IDE obsługujące C#)  
- Aktywna licencja Aspose.Words dla .NET (bezpłatna wersja próbna działa w ocenie)  
- Podstawowa znajomość C# i koncepcji dokumentów Word  

Nie są wymagane dodatkowe pakiety NuGet poza **Aspose.Words**.

## Krok 1: Skonfiguruj Aspose.Words w swoim projekcie

1. Utwórz nowy projekt konsolowy:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Dodaj pakiet Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Otwórz wygenerowany plik `Program.cs`; będziesz tam pisać cały kod dla uproszczenia.

> **Wskazówka:** Jeśli masz płatną licencję, wywołaj `License license = new License(); license.SetLicense("Aspose.Words.lic");` na początku `Main`, aby uniknąć znaków wodnych wersji ewaluacyjnej.

## Krok 2: Utwórz nowy pusty dokument

Pierwsza część **jak wstawić ActiveX** polega na posiadaniu obiektu `Document`, z którym można pracować.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` pozycjonuje kursor, wstawia tekst, obrazy i, co ważne dla nas, kontrolki ActiveX.

## Krok 3: Dodaj przycisk polecenia (krok „dodaj przycisk polecenia”)

Kontrolki ActiveX są wstawiane za pomocą metody `InsertForms2OleControl`. Tutaj umieszczamy **przycisk polecenia** w określonym miejscu na stronie.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Wartość wyliczenia `OleControlType.CommandButton` informuje Aspose.Words, aby utworzyć przycisk, który może wywoływać zdarzenia kliknięcia po otwarciu dokumentu w Wordzie.

## Krok 4: Ustaw podpis przycisku (krok „ustaw podpis przycisku”)

Przycisk bez etykiety jest mylący. Użyj właściwości `Caption`, aby określić tekst widoczny dla użytkowników.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Możesz także dostosować inne właściwości wizualne, takie jak `ForeColor`, `BackColor` czy `Font`. Te właściwości są częścią klasy `Forms2OleControl` i zachowują się jak standardowe kontrolki WinForms.

## Krok 5: Zapisz dokument zawierający przycisk

Teraz, gdy przycisk jest skonfigurowany, zapisz dokument na dysku.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Kiedy otworzysz `CommandButton.docx` w Microsoft Word, zobaczysz przycisk, na który można kliknąć, oznaczony **Click Me!**. Jeśli zabezpieczenia makr na to pozwalają, kliknięcie przycisku wywoła domyślną akcję ( którą możesz później powiązać z makrem VBA).

## Krok 6: Wygeneruj interaktywny przycisk – testowanie wyniku

Aby potwierdzić, że przycisk jest naprawdę interaktywny:

1. Otwórz zapisany plik w Microsoft Word.  
2. Jeśli **Design Mode** jest wyłączony, zobaczysz zwykły przycisk, który można kliknąć.  
3. Przełącz na **Design Mode** (Developer → Design Mode), aby edytować jego właściwości lub przypisać makro.

> **Dlaczego to działa:** Kontrolka ActiveX jest przechowywana jako obiekt OLE wewnątrz pakietu *.docx*. Word interpretuje dane OLE i renderuje kontrolkę w czasie wykonywania, dając Ci żywy, interaktywny element UI.

## Typowe pułapki przy nauce wstawiania ActiveX

| Objaw | Przyczyna | Rozwiązanie |
|-------|-----------|-------------|
| Przycisk nie pojawia się w Wordzie | Współrzędne prostokąta znajdują się poza marginesami strony | Użyj `builder.PageSetup`, aby pobrać wymiary strony i utrzymać prostokąt wewnątrz nich |
| Podpis jest pusty | Właściwość `Caption` ustawiona po zapisaniu dokumentu | Zawsze ustawiaj `Caption` **przed** wywołaniem `doc.Save` |
| Ostrzeżenie bezpieczeństwa przy otwieraniu | Ustawienia zabezpieczeń makr/ActiveX w Wordzie | Poproś użytkowników o włączenie kontrolek ActiveX dla lokalizacji dokumentu lub podpisz dokument cyfrowo |
| Kontrolka wygląda zniekształcona | Nieprawidłowy stosunek szerokości do wysokości | Dostosuj wartości `RectangleF`, aby zachować właściwy stosunek proporcji (np. 120 × 30 punktów) |

## Pełny kod źródłowy – utwórz przycisk w dokumencie Word w jednym pliku

Poniżej znajduje się pełny, działający program, który demonstruje **jak wstawić ActiveX**, **dodać przycisk polecenia**, **ustawić podpis przycisku** oraz **wygenerować interaktywny przycisk**. Zapisz go jako `Program.cs` i uruchom `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Oczekiwany wynik:** Po uruchomieniu programu konsola wyświetli ścieżkę do pliku, a otwarcie wygenerowanego `CommandButton.docx` pokaże przycisk oznaczony **Click Me!** umieszczony 100 pt od lewej i górnej krawędzi strony.

## Rozszerz rozwiązanie – kolejne kroki

Teraz, gdy znasz **jak wstawić ActiveX** i masz działający przykład **utwórz przycisk w dokumencie Word**, możesz eksplorować:

- **Przypisywanie makra VBA** do przycisku (`commandButton.OnClick = "MyMacro"` za pomocą edytora makr w Wordzie)  
- **Dodawanie innych kontrolek ActiveX** takich jak `CheckBox`, `ComboBox` czy `TextBox` (zmień wyliczenie `OleControlType`)  
- **Stylowanie przycisku**

## Co powinieneś nauczyć się dalej?

Poniższe samouczki obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}