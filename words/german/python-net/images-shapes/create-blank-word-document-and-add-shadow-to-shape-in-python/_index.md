---
category: general
date: 2026-12-01
description: Erstelle ein leeres Word‑Dokument in Python, lerne dann, wie man einer
  Form einen Schatten hinzufügt, den Schatteneffekt anwendet und die Schatten‑Opazität
  für professionelle Dokumente ändert.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: de
lastmod: 2026-12-01
og_description: Erstelle ein leeres Word‑Dokument in Python, füge dann einer Form
  einen Schatten hinzu, wende den Schatteneffekt an und ändere die Schatten‑Opazität
  für professionelle Dokumente.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Erstelle ein leeres Word‑Dokument und füge einer Form in Python einen Schatten
  hinzu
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
title: Erstelle ein leeres Word‑Dokument und füge einer Form in Python einen Schatten
  hinzu
url: /de/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Leeres Word‑Dokument erstellen und Schatten zu einer Form in Python hinzufügen

Wenn Sie ein **leeres Word‑Dokument** mit Aspose.Words für Python erstellen möchten, zeigt Ihnen diese Anleitung die genauen Schritte. Sie erfahren außerdem, **wie man einer Form einen Schatten hinzufügt**, **Schatteneinstellungen anwendet** und **die Schatten‑Deckkraft ändert**, um ein professionelles Aussehen zu erzielen.

Ein leeres Dokument ist die Grundlage für jede Word‑Automatisierungsaufgabe. Am Ende dieses Tutorials können Sie eine leere `.docx` erzeugen, eine Form einfügen und das Schatten‑Design der Form anpassen – alles mit wenigen Zeilen Python‑Code.

## Was Sie benötigen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* Python 3.8 oder neuer.
* Das `aspose-words`‑Paket (`pip install aspose-words`).
* Grundkenntnisse in Python‑Programmierung.
* Eine IDE oder einen Text‑Editor Ihrer Wahl.

Diese Voraussetzungen garantieren, dass der Code ohne zusätzliche Konfiguration läuft.

## Leeres Word‑Dokument erstellen – erste Einrichtung

Der erste Schritt besteht darin, ein leeres `Document`‑Objekt zu instanziieren. Dieses Objekt stellt eine völlig leere Word‑Datei dar, die Sie später mit Inhalt füllen können.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` erzeugt eine In‑Memory‑Repräsentation einer `.docx`‑Datei ohne Absätze, Tabellen oder Formen. Das Starten mit einer sauberen Leinwand stellt sicher, dass jede von Ihnen vorgenommene Formatierung vollständig unter Ihrer Kontrolle steht.

## Eine Form zum Dokument hinzufügen

Ein Schatten kann nur auf ein Zeichenobjekt angewendet werden. Hier fügen wir auf der ersten Seite eine einfache Rechteck‑Form ein.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` bietet eine bequeme API zum Einfügen von Objekten. Die Form wird zum ersten Kind des Dokument‑Knotenbaums, was für den nächsten Schritt, der die Form abruft, erforderlich ist.

## Wie man einer Form einen Schatten hinzufügt

Jetzt lokalisieren wir die gerade hinzugefügte Form und aktivieren ihren Schatten. Das `ShadowFormat`‑Objekt steuert jeden visuellen Aspekt des Schattens.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Das Setzen von `visible` auf `True` schaltet den Schatten ein. Wenn das Dokument keine Formen enthält, würde `get_child` einen Fehler auslösen; stellen Sie also sicher, dass eine Form existiert, bevor Sie diese Methode aufrufen (wie im vorherigen Schritt).

## Schatten‑Effekteinstellungen anwenden

Das Aussehen eines Schattens wird durch Versatz, Unschärferadius und Farbe definiert. Durch Anpassen dieser Werte können Sie reale Lichtverhältnisse nachahmen.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` und `offset_y` verschieben den Schatten relativ zur Form.
* `blur` bestimmt, wie unscharf der Schattenrand erscheint.
* `color` lässt Sie jeden RGB‑Wert wählen; Schwarz ist ein gängiger Standard.

Diese Parameter zusammen bilden die **apply shadow effect**‑Logik, die Sie für die meisten Dokumente benötigen.

## Schatten‑Deckkraft für ein feines Aussehen ändern

Die Deckkraft steuert, wie transparent der Schatten wirkt. Ein Wert von `0` ist vollständig transparent, während `1` völlig undurchsichtig ist.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Durch Feinabstimmung von `opacity` können Sie subtile Tiefenhinweise oder kräftige, dramatische Schatten erzeugen. Damit ist der **change shadow opacity**‑Teil des Tutorials abgeschlossen.

## Dokument speichern

Nachdem Sie den Schatten konfiguriert haben, schreiben Sie das Dokument auf die Festplatte. Sie können die resultierende Datei in Microsoft Word öffnen, um den Effekt zu überprüfen.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Wenn Sie *ShadowShape.docx* öffnen, sehen Sie eine leere Seite, die ein Rechteck mit einem weichen, halbtransparenten Schatten enthält, der in beide Richtungen um 5 pt versetzt ist.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Ergebnis der Erstellung eines leeren Word‑Dokuments mit einer Form, die einen Schatteneffekt aufweist"}

*Das obige Bild zeigt das Endergebnis: eine Rechteck‑Form mit einem sichtbaren, angewendeten Schatten.*

## Vollständiges ausführbares Beispiel

Alle Schritte zusammen ergeben ein eigenständiges Skript, das Sie sofort ausführen können.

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

**Erwartete Ausgabe:** Eine Datei namens *ShadowShape.docx*, die eine einzelne Seite mit einem Rechteck enthält, das einen zu 50 % undurchsichtigen, unscharfen Schatten wirft, der um 5 pt versetzt ist.

## Häufige Fallstricke und bewährte Tipps

* **Existenz der Form:** Fügen Sie immer eine Form hinzu, bevor Sie versuchen, auf `shadow_format` zuzugreifen. Das Abrufen einer nicht vorhandenen Form löst einen `ValueError` aus.
* **Einheiten:** Versätze und Unschärfe werden in Punkten gemessen (1 pt = 1/72 in). Passen Sie diese Zahlen an das Layout des endgültigen Dokuments an.
* **Performance:** Das Aktivieren von Schatten bei vielen Formen kann die Dateigröße erhöhen. Verwenden Sie sie sparsam für Überschriften oder hervorgehobene Grafiken.
* **Farbkonsistenz:** Wenn Ihr Dokument eine Unternehmensfarbpalette verwendet, setzen Sie `shadow.color` entsprechend, um ein einheitliches Erscheinungsbild zu gewährleisten.

## Fazit

Sie wissen jetzt, wie man in Python **ein leeres Word‑Dokument erstellt**, **einer Form einen Schatten hinzufügt**, **Schatteneinstellungen anwendet** und **die Schatten‑Deckkraft ändert**, um einen polierten visuellen Stil zu erreichen. Das vollständige Beispiel demonstriert einen minimalen, aber funktionalen Workflow, der für komplexere Szenarien wie mehrere Formen, Verlaufsschatten oder dynamische Deckkraft basierend auf Benutzereingaben erweitert werden kann.

### Was kommt als Nächstes?

* Erkunden Sie **add shadow to shape** mit verschiedenen `ShapeType`‑Werten (z. B. `ELLIPSE`, `CLOUD`).
* Kombinieren Sie Schatten mit anderen Formatierungsoptionen wie Abschrägungen oder Spiegelungen.
* Automatisieren Sie die Massenverarbeitung vorhandener Dokumente, um einheitliche Schattenstile über eine gesamte Berichtssuite hinweg hinzuzufügen.

Experimentieren Sie gern mit den Parametern und integrieren Sie diese Technik in Ihre eigenen Dokument‑Generierung‑Pipelines. Viel Spaß beim Coden!


## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}