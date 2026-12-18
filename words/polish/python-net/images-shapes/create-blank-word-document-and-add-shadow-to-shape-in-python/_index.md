---
category: general
date: 2026-12-01
description: Utwórz pusty dokument Word w Pythonie, a następnie dowiedz się, jak dodać
  cień do kształtu, zastosować efekt cienia i zmienić krycie cienia, aby uzyskać dopracowane
  dokumenty.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: pl
lastmod: 2026-12-01
og_description: Utwórz pusty dokument Word w Pythonie, następnie dodaj cień do kształtu,
  zastosuj efekt cienia i zmień krycie cienia, aby uzyskać dopracowane dokumenty.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Utwórz pusty dokument Word i dodaj cień do kształtu w Pythonie
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Utwórz pusty dokument Word i dodaj cień do kształtu w Pythonie
url: /pl/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Utwórz pusty dokument Word i dodaj cień do kształtu w Pythonie

Jeśli potrzebujesz **utworzyć pusty dokument Word** przy użyciu Aspose.Words for Python, ten przewodnik pokaże Ci dokładne kroki. Odkryjesz także **jak dodać cień** do kształtu, **zastosować efekt cienia** oraz **zmienić krycie cienia**, aby uzyskać profesjonalny wygląd.

Pusty dokument jest płótnem dla każdego zadania automatyzacji Worda. Po zakończeniu tego tutorialu będziesz w stanie wygenerować pusty plik `.docx`, wstawić kształt i dostosować wygląd jego cienia — wszystko przy użyciu kilku linii kodu w Pythonie.

## Czego będziesz potrzebować

Zanim rozpoczniesz, upewnij się, że masz:

* Python 3.8 lub nowszy.
* Pakiet `aspose-words` (`pip install aspose-words`).
* Podstawową znajomość programowania w Pythonie.
* IDE lub edytor tekstu według własnego wyboru.

Te wymagania wstępne gwarantują, że kod uruchomi się bez dodatkowej konfiguracji.

## Utworzenie pustego dokumentu Word – wstępna konfiguracja

Pierwszym krokiem jest utworzenie pustego obiektu `Document`. Ten obiekt reprezentuje całkowicie pusty plik Word, który później możesz wypełnić treścią.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` tworzy w‑pamięci reprezentację pliku `.docx` bez akapitów, tabel ani kształtów. Rozpoczęcie od czystego arkusza zapewnia pełną kontrolę nad wszelkimi formatowaniami, które dodasz.

## Dodanie kształtu do dokumentu

Cień może być zastosowany wyłącznie do obiektu rysunkowego. Tutaj wstawiamy prosty prostokąt na pierwszej stronie.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` udostępnia wygodne API do wstawiania obiektów. Kształt staje się pierwszym dzieckiem drzewa węzłów dokumentu, co jest wymagane w następnym kroku, który pobiera ten kształt.

## Jak dodać cień do kształtu

Teraz lokalizujemy właśnie dodany kształt i włączamy jego cień. Obiekt `ShadowFormat` kontroluje każdy wizualny aspekt cienia.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Ustawienie `visible` na `True` włącza cień. Jeśli dokument nie zawiera żadnych kształtów, `get_child` zgłosi błąd; dlatego upewnij się, że kształt istnieje przed wywołaniem tej metody (tak jak zrobiliśmy w poprzednim kroku).

## Zastosowanie ustawień efektu cienia

Wygląd cienia definiowany jest przez przesunięcie, promień rozmycia i kolor. Dostosowanie tych wartości pozwala na odtworzenie rzeczywistego oświetlenia.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` i `offset_y` przesuwają cień względem kształtu.  
* `blur` określa, jak rozmyta jest krawędź cienia.  
* `color` pozwala wybrać dowolną wartość RGB; czarny jest częstym domyślnym wyborem.

Te parametry razem tworzą logikę **zastosowania efektu cienia**, której potrzebujesz w większości dokumentów.

## Zmiana krycia cienia dla precyzyjnego wyglądu

Krycie kontroluje, jak przezroczysty jest cień. Wartość `0` oznacza całkowitą przezroczystość, natomiast `1` – pełną nieprzezroczystość.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Poprzez regulację `opacity` możesz tworzyć subtelne wskazówki głębi lub odważne, dramatyczne cienie. To kończy część **zmiany krycia cienia** w tutorialu.

## Zapisanie dokumentu

Po skonfigurowaniu cienia zapisz dokument na dysku. Możesz otworzyć powstały plik w Microsoft Word, aby zweryfikować efekt.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Po otwarciu *ShadowShape.docx* zobaczysz pustą stronę zawierającą prostokąt z miękkim, półprzezroczystym cieniem przesuniętym o 5 pt w obu kierunkach.

![Wynik tworzenia pustego dokumentu Word z kształtem posiadającym efekt cienia](https://example.com/placeholder-image.png){: .center-image alt="Wynik tworzenia pustego dokumentu Word z kształtem posiadającym efekt cienia"}

*Powyższy obrazek przedstawia końcowy rezultat: prostokątny kształt z widocznym zastosowanym cieniem.*

## Pełny, gotowy do uruchomienia przykład

Połączenie wszystkich kroków daje Ci samodzielny skrypt, który możesz od razu uruchomić.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Oczekiwany wynik:** Plik o nazwie *ShadowShape.docx* zawierający jedną stronę z prostokątem, który rzuca 50 % nieprzezroczysty, rozmyty cień przesunięty o 5 pt.

## Typowe pułapki i wskazówki najlepszych praktyk

* **Istnienie kształtu:** Zawsze dodawaj kształt przed próbą dostępu do jego `shadow_format`. Próba pobrania nieistniejącego kształtu skutkuje `ValueError`.  
* **Jednostki:** Przesunięcia i rozmycie mierzone są w punktach (1 pt = 1/72 in). Dostosuj te liczby w zależności od układu końcowego dokumentu.  
* **Wydajność:** Włączanie cieni dla wielu kształtów może zwiększyć rozmiar pliku. Używaj ich oszczędnie, np. w nagłówkach lub grafikach wyróżniających.  
* **Spójność kolorów:** Jeśli dokument korzysta z firmowej palety kolorów, ustaw `shadow.color` tak, aby pasował do tej palety, zapewniając jednolity wygląd.

## Zakończenie

Teraz wiesz, jak **utworzyć pusty dokument Word** w Pythonie, **dodać cień do kształtu**, **zastosować efekt cienia** oraz **zmienić krycie cienia**, aby uzyskać dopracowany styl wizualny. Pełny przykład demonstruje minimalny, a jednocześnie funkcjonalny przepływ pracy, który można rozbudować o bardziej złożone scenariusze, takie jak wiele kształtów, cienie gradientowe czy dynamiczne krycie w zależności od danych wejściowych.

### Co dalej?

* Eksploruj **dodawanie cienia do kształtu** z różnymi wartościami `ShapeType` (np. `ELLIPSE`, `CLOUD`).  
* Łącz cienie z innymi opcjami formatowania, takimi jak fazety czy odbicia.  
* Automatyzuj przetwarzanie wsadowe istniejących dokumentów, aby dodać spójny styl cieni w całym zestawie raportów.

Śmiało eksperymentuj z parametrami i włącz tę technikę do własnych potoków generowania dokumentów. Powodzenia w kodowaniu!

## Co powinieneś nauczyć się dalej?

Poniższe tutoriale obejmują ściśle powiązane tematy, które rozwijają techniki przedstawione w tym przewodniku. Każdy zasób zawiera kompletne działające przykłady kodu z wyjaśnieniami krok po kroku, aby pomóc Ci opanować dodatkowe funkcje API i odkrywać alternatywne podejścia implementacyjne w własnych projektach.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}