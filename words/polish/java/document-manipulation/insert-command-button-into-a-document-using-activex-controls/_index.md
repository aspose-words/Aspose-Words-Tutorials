---
category: general
date: 2026-12-01
description: Wstaw przycisk polecenia do dokumentu za pomocą ActiveX. Dowiedz się,
  jak dodać interaktywny przycisk, ustawić tekst przycisku i dodać kontrolkę ActiveX
  w kilku krokach.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: pl
lastmod: 2026-12-01
og_description: Wstaw przycisk polecenia przy użyciu kontrolek ActiveX. Ten przewodnik
  pokazuje, jak dodać interaktywny przycisk, ustawić tekst przycisku i szybko dodać
  kontrolkę ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Wstaw przycisk polecenia z ActiveX – przewodnik krok po kroku
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Wstaw przycisk polecenia do dokumentu przy użyciu kontrolek ActiveX
url: /pl/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wstaw przycisk polecenia do dokumentu przy użyciu kontrolek ActiveX

Jeśli potrzebujesz **wstawić przycisk polecenia** do dokumentu, ten tutorial pokazuje kompletny proces. Zobaczysz, jak dodać interaktywny przycisk, ustawić jego etykietę i osadzić kontrolkę ActiveX przy użyciu kilku linii kodu.

Wielu deweloperów zastanawia się **jak dodać przycisk** do układu w stylu Worda bez otwierania pełnego interfejsu użytkownika. Po zakończeniu tego przewodnika będziesz mieć wielokrotnego użytku fragment kodu, który działa z dowolną biblioteką budującą obsługującą OLE, oraz zrozumiesz pułapki związane z rozmiarem, pozycjonowaniem i obsługą etykiet.

## Wymagania wstępne

Przed rozpoczęciem upewnij się, że masz:

* Projekt .NET targetujący .NET 6 lub nowszy (kod działa również na .NET Framework 4.8).  
* Odwołanie do biblioteki budującej dokumenty, która udostępnia `builder.insertForms2OleControl`.  
* Podstawową znajomość C# oraz koncepcji OLE/ActiveX.

Nie są wymagane dodatkowe pakiety NuGet poza samą biblioteką buildera.

## Wstaw przycisk polecenia przy użyciu buildera dokumentu

Pierwszym krokiem jest wywołanie metody `insertForms2OleControl` buildera. Metoda ta tworzy kontrolkę OLE typu **CommandButton** i zwraca instancję `Forms2OleControl`, którą możesz dalej konfigurować.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Dlaczego to działa:**  
`InsertForms2OleControl` rejestruje kontrolkę jako obiekt OLE, który dokument‑gospodarz traktuje jak każdy inny osadzony element. Metoda zwraca silnie typowany wrapper (`Forms2OleControl`), który udostępnia właściwości takie jak `Caption`, `Enabled` oraz haki zdarzeń.

## Dodaj interaktywny przycisk do układu

Po tym, jak kontrolka znajduje się w dokumencie, możesz chcieć uczynić ją wizualnie wyróżniającą się lub dodać dodatkowe zachowanie UI. Builder zazwyczaj udostępnia metody do ustawiania właściwości bezpośrednio na zwróconym obiekcie.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Wskazówka:**  
Gdy planujesz dystrybuować dokument do użytkowników, którzy mogą mieć różne ustawienia DPI ekranu, preferuj jednostki punktowe (jak pokazano) zamiast wartości w pikselach. Zapewnia to prawidłowe skalowanie przycisku na różnych urządzeniach.

## Ustaw tekst przycisku (caption)

Jednym z najczęstszych wymagań jest **ustawienie tekstu przycisku**, aby użytkownicy wiedzieli, co robi kontrolka. Właściwość `Caption` kontroluje widoczną etykietę na CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Jeśli później będziesz musiał zmienić etykietę w zależności od warunków w czasie wykonywania, po prostu przypisz nowy ciąg znaków do `Caption`. Zmiana jest zachowywana w strumieniu OLE, więc dokument odzwierciedli nowy tekst przy następnym otwarciu.

## Dodaj kontrolkę ActiveX – końcowe uwagi

Gdy **dodajesz kontrolki activex**, pamiętaj o następujących kwestiach:

| Rozważanie                | Rekomendacja                                            |
|------------------------------|-----------------------------------------------------------|
| Ustawienia bezpieczeństwa            | Upewnij się, że aplikacja‑gospodarz ufa kontrolce ActiveX.   |
| Kompatybilność                | Przetestuj na najniższej wersji Office, którą zamierzasz wspierać. |
| Obsługa zdarzeń               | Większość builderów pozwala powiązać zdarzenia VBA lub .NET po wstawieniu. |
| Serializacja                | Zapisz dokument po każdej modyfikacji, aby uniknąć utraty danych. |

Poniżej znajduje się kompaktowa wersja, która łączy wszystkie kroki w jedną metodę, którą możesz ponownie używać w całym projekcie:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Jak dodać przycisk** przy użyciu pomocnika:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Uruchomienie programu tworzy dokument zawierający w pełni funkcjonalny CommandButton gotowy do interakcji z użytkownikiem.

## Oczekiwany wynik

Po otwarciu wygenerowanego dokumentu w kompatybilnym hostie (np. Microsoft Word), powinieneś zobaczyć:

* Prostokątny przycisk umieszczony 200 pt od lewej krawędzi i 100 pt od górnej krawędzi.  
* Rozmiar przycisku to 150 pt × 50 pt.  
* Etykieta zawiera **Click Me** (lub dowolny podany przez Ciebie caption).  

Kliknięcie przycisku wywoła jego domyślną akcję (zwykle placeholder makra), chyba że dołączysz własny kod zdarzenia.

## Typowe pułapki i jak ich unikać

| Objaw                              | Przyczyna                              | Rozwiązanie |
|--------------------------------------|------------------------------------|-----|
| Przycisk wyświetla się jako pusty prostokąt       | Aplikacja‑gospodarz blokuje ActiveX   | Dostosuj ustawienia bezpieczeństwa lub podpisz kontrolkę. |
| Etykieta się nie wyświetla                | Nieprawidłowa właściwość (`Text` vs `Caption`) | Użyj `Caption` dla kontrolek CommandButton. |
| Przycisk jest źle wyrównany                  | Mieszanie jednostek pikseli i punktów       | Trzymaj się jednostek punktowych; builder oczekuje punktów. |

## Kolejne kroki

* **Dodaj akcje interaktywnego przycisku** poprzez połączenie kontrolki z makrem VBA lub obsługą zdarzeń .NET.  
* Zbadaj inne kontrolki ActiveX (np. `CheckBox`, `ComboBox`) używając tego samego wzorca `InsertForms2OleControl`.  
* Jeśli potrzebujesz **dodać interaktywny przycisk** na wielu stronach, kapsułkuj logikę wstawiania w klasie pomocniczej, jak pokazano powyżej.

---

### Podsumowanie

Teraz wiesz, jak **wstawić przycisk polecenia** do dokumentu, **dodać funkcje interaktywnego przycisku**, **ustawić tekst przycisku** oraz poprawnie **dodać kontrolkę activex** przy użyciu prostego fragmentu C#. Eksperymentuj z różnymi rozmiarami, etykietami i powiązaniami zdarzeń, aby dostosować przycisk do przepływu pracy Twojej aplikacji.

Miłego kodowania i zachęcam do dzielenia się swoimi wariantami w komentarzach!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każde źródło zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Jak wstawić przycisk ActiveX w Word – Ustaw etykietę przycisku](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Jak ustawić pozycję przycisku w dokumencie Word przy użyciu Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Utwórz pusty dokument Word i dodaj przycisk ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}