---
category: general
date: 2026-12-01
description: Skapa ett tomt Word‑dokument i Python, lär dig sedan hur du lägger till
  skugga på en form, applicerar skuggeffekt och ändrar skuggans opacitet för polerade
  dokument.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: sv
lastmod: 2026-12-01
og_description: Skapa ett tomt Word‑dokument i Python, lägg sedan till skugga på en
  form, applicera skuggeffekt och ändra skuggans opacitet för polerade dokument.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Skapa ett tomt Word‑dokument och lägg till skugga på en form i Python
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
title: Skapa ett tomt Word‑dokument och lägg till skugga på en form i Python
url: /sv/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Skapa tomt Word-dokument och lägg till skugga på form i Python

Om du behöver **skapa tomt Word-dokument** med Aspose.Words för Python, visar den här guiden de exakta stegen. Du kommer också att upptäcka **lägga till skugga** till en form, **tillämpa skuggeffekt**, och **ändra skuggans opacitet** för ett professionellt utseende.

Ett tomt dokument är duken för varje Word‑automatiseringsuppgift. I slutet av den här handledningen kommer du att kunna generera en tom `.docx`, infoga en form och anpassa dess skuggutseende – allt med några få rader Python‑kod.

## Vad du behöver

Innan du börjar, se till att du har:

* Python 3.8 eller nyare.
* `aspose-words`-paketet (`pip install aspose-words`).
* Grundläggande kunskap om Python-programmering.
* En IDE eller textredigerare du föredrar.

Dessa förutsättningar garanterar att koden körs utan ytterligare konfiguration.

## Skapa tomt Word-dokument – initial konfiguration

Det första steget är att instansiera ett tomt `Document`‑objekt. Detta objekt representerar en helt tom Word‑fil som du senare kan fylla med innehåll.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` skapar en in‑memory‑representation av en `.docx`‑fil utan stycken, tabeller eller former. Att börja från en ren tavla säkerställer att all formatering du lägger till är helt under din kontroll.

## Lägg till en form i dokumentet

En skugga kan endast appliceras på ett ritobjekt. Här infogar vi en enkel rektangel på den första sidan.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` tillhandahåller ett bekvämt API för att infoga objekt. Formen blir det första barnet i dokumentets nodträd, vilket krävs för nästa steg som hämtar formen.

## Så lägger du till skugga på en form

Nu lokaliserar vi formen vi just lagt till och aktiverar dess skugga. `ShadowFormat`‑objektet styr varje visuellt aspekt av skuggan.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Att sätta `visible` till `True` slår på skuggan. Om dokumentet inte innehåller några former skulle `get_child` kasta ett fel; se därför till att en form finns innan du anropar denna metod (som vi gjorde i föregående steg).

## Tillämpa skuggeffektinställningar

En skuggas utseende definieras av offset, blur‑radie och färg. Genom att justera dessa värden kan du efterlikna verklig belysning.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` och `offset_y` flyttar skuggan relativt till formen.
* `blur` bestämmer hur suddig skuggkanten blir.
* `color` låter dig välja vilket RGB‑värde som helst; svart är ett vanligt standardvärde.

Dessa parametrar tillsammans utgör logiken för **tillämpa skuggeffekt** som du behöver för de flesta dokument.

## Ändra skuggans opacitet för finjusterat utseende

Opacitet styr hur genomskinlig skuggan ser ut. Ett värde på `0` är helt genomskinligt, medan `1` är helt ogenomskinligt.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Genom att justera `opacity` kan du skapa subtila djupindikationer eller djärva, dramatiska skuggor. Detta avslutar delen **ändra skuggans opacitet** i handledningen.

## Spara dokumentet

Efter att ha konfigurerat skuggan, skriv dokumentet till disk. Du kan öppna den resulterande filen i Microsoft Word för att verifiera effekten.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

När du öppnar *ShadowShape.docx* kommer du att se en tom sida som innehåller en rektangel med en mjuk, halvgenomskinlig skugga förskjuten med 5 pt i båda riktningarna.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Resultat av att skapa tomt Word-dokument med en form som har en skuggeffekt"}

*Bilden ovan visar slutresultatet: en rektangel med en synlig skugga applicerad.*

## Fullt körbart exempel

Genom att sätta ihop alla steg får du ett självständigt skript som du kan köra omedelbart.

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

**Förväntat resultat:** En fil med namnet *ShadowShape.docx* som innehåller en enda sida med en rektangel som kastar en 50 % opak, suddig skugga förskjuten med 5 pt.

## Vanliga fallgropar och bästa praxis‑tips

* **Shape existence:** Lägg alltid till en form innan du försöker komma åt dess `shadow_format`. Att försöka hämta en icke‑existerande form kastar ett `ValueError`.
* **Units:** Offset och blur mäts i punkter (1 pt = 1/72 tum). Justera dessa siffror baserat på det slutliga dokumentets layout.
* **Performance:** Att aktivera skuggor på många former kan öka filstorleken. Använd dem sparsamt för rubriker eller framhävande grafik.
* **Color consistency:** Om ditt dokument använder en företagsfärgglad palett, sätt `shadow.color` så att den matchar paletten för ett enhetligt utseende.

## Slutsats

Du vet nu hur du **skapar tomt Word-dokument** i Python, **lägger till skugga på form**, **tillämpa skuggeffekt**, och **ändrar skuggans opacitet** för att uppnå en polerad visuell stil. Det kompletta exemplet visar ett minimalt men funktionellt arbetsflöde som kan utökas för mer komplexa scenarier som flera former, gradientskuggor eller dynamisk opacitet baserad på användarinput.

### Vad blir nästa?

* Utforska **add shadow to shape** med olika `ShapeType`-värden (t.ex. `ELLIPSE`, `CLOUD`).
* Kombinera skuggor med andra formateringsalternativ som fasetter eller reflektioner.
* Automatisera massbearbetning av befintliga dokument för att lägga till konsekvent skuggstilning i en rapportsvit.

Känn dig fri att experimentera med parametrarna och integrera denna teknik i dina egna dokument‑genereringspipeline. Lycka till med kodandet!

## Vad bör du lära dig härnäst?

Följande handledningar täcker närbesläktade ämnen som bygger på teknikerna som demonstrerats i den här guiden. Varje resurs innehåller kompletta fungerande kodexempel med steg‑för‑steg‑förklaringar för att hjälpa dig bemästra ytterligare API‑funktioner och utforska alternativa implementeringsmetoder i dina egna projekt.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}