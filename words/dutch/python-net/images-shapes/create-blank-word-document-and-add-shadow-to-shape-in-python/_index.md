---
category: general
date: 2026-12-01
description: Maak een leeg Word‑document in Python, leer vervolgens hoe je een schaduw
  aan een vorm toevoegt, een schaduweffect toepast en de schaduw‑opaciteit wijzigt
  voor gepolijste documenten.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: nl
lastmod: 2026-12-01
og_description: Maak een leeg Word‑document in Python, voeg vervolgens een schaduw
  toe aan een vorm, pas het schaduweffect toe en wijzig de schaduwdoorzichtigheid
  voor gepolijste documenten.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Maak een leeg Word‑document en voeg een schaduw toe aan een vorm in Python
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
title: Maak een leeg Word‑document en voeg een schaduw toe aan een vorm in Python
url: /nl/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Maak een leeg Word‑document en voeg een schaduw toe aan een vorm in Python

Als je een **leeg Word‑document** wilt maken met Aspose.Words for Python, laat deze gids je de exacte stappen zien. Je ontdekt ook **hoe je een schaduw toevoegt** aan een vorm, **een schaduweffect toepast**, en **de schaduw‑opaciteit wijzigt** voor een professionele uitstraling.

Een leeg document is het canvas voor elke Word‑automatiseringstaak. Aan het einde van deze tutorial kun je een lege `.docx` genereren, een vorm invoegen en het schaduw‑uiterlijk aanpassen — allemaal met een paar regels Python‑code.

## Wat je nodig hebt

Voordat je begint, zorg dat je het volgende hebt:

* Python 3.8 of nieuwer.  
* Het `aspose-words`‑pakket (`pip install aspose-words`).  
* Basiskennis van Python‑programmeren.  
* Een IDE of teksteditor naar keuze.

Deze vereisten garanderen dat de code zonder extra configuratie draait.

## Leeg Word‑document maken – eerste setup

De eerste stap is het instantieren van een leeg `Document`‑object. Dit object vertegenwoordigt een volledig leeg Word‑bestand dat je later kunt vullen met inhoud.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` maakt een in‑memory representatie van een `.docx`‑bestand zonder alinea’s, tabellen of vormen. Beginnen met een schone lei zorgt ervoor dat elke opmaak die je toevoegt volledig onder jouw controle staat.

## Een vorm aan het document toevoegen

Een schaduw kan alleen op een tekenobject worden toegepast. Hier voegen we een eenvoudige rechthoek toe op de eerste pagina.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` biedt een handige API voor het invoegen van objecten. De vorm wordt het eerste kind van de document‑node‑boom, wat nodig is voor de volgende stap die de vorm ophaalt.

## Hoe je een schaduw aan een vorm toevoegt

Nu zoeken we de zojuist toegevoegde vorm en schakelen we de schaduw in. Het `ShadowFormat`‑object regelt elk visueel aspect van de schaduw.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Het instellen van `visible` op `True` zet de schaduw aan. Als het document geen vormen bevat, zou `get_child` een fout veroorzaken; zorg er dus voor dat er een vorm bestaat voordat je deze methode aanroept (zoals we in de vorige stap deden).

## Schaduweffect‑instellingen toepassen

Het uiterlijk van een schaduw wordt bepaald door offset, vervagingsradius en kleur. Het aanpassen van deze waarden laat je realistische verlichting nabootsen.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` en `offset_y` verplaatsen de schaduw ten opzichte van de vorm.  
* `blur` bepaalt hoe wazig de rand van de schaduw verschijnt.  
* `color` laat je elke RGB‑waarde kiezen; zwart is een veelgebruikt standaard.

Deze parameters vormen samen de **apply shadow effect**‑logica die je voor de meeste documenten nodig hebt.

## Schaduw‑opaciteit wijzigen voor een fijn afgestemd uiterlijk

Opaciteit bepaalt hoe transparant de schaduw eruitziet. Een waarde van `0` is volledig transparant, terwijl `1` volledig ondoorzichtig is.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Door `opacity` aan te passen, kun je subtiele diepte‑indicatiewaarden of gedurfde, dramatische schaduwen creëren. Hiermee is het **change shadow opacity**‑deel van de tutorial voltooid.

## Het document opslaan

Na het configureren van de schaduw, schrijf je het document naar schijf. Je kunt het resulterende bestand in Microsoft Word openen om het effect te verifiëren.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Wanneer je *ShadowShape.docx* opent, zie je een lege pagina met een rechthoek en een zachte, half‑transparante schaduw die 5 pt in beide richtingen is verschoven.

![Resultaat van het maken van een leeg Word-document met een vorm met een schaduweffect](https://example.com/placeholder-image.png){: .center-image alt="Resultaat van het maken van een leeg Word-document met een vorm met een schaduweffect"}

*De bovenstaande afbeelding toont de uiteindelijke output: een rechthoekige vorm met een zichtbare schaduw toegepast.*

## Volledig uitvoerbaar voorbeeld

Alle stappen samen vormen een zelfstandige script dat je direct kunt uitvoeren.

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

**Verwachte output:** Een bestand genaamd *ShadowShape.docx* met één pagina waarop een rechthoek een 50 % ondoorzichtige, vervaagde schaduw werpt die 5 pt is verschoven.

## Veelvoorkomende valkuilen en best‑practice tips

* **Bestaan van vorm:** Voeg altijd een vorm toe voordat je `shadow_format` probeert te benaderen. Het ophalen van een niet‑bestaande vorm veroorzaakt een `ValueError`.  
* **Eenheden:** Offsets en vervaging worden gemeten in punten (1 pt = 1/72 in). Pas deze getallen aan op basis van de uiteindelijke lay‑out van het document.  
* **Prestaties:** Het inschakelen van schaduwen op veel vormen kan de bestandsgrootte vergroten. Gebruik ze spaarzaam voor koppen of opvallende grafische elementen.  
* **Kleurconsistentie:** Als je document een bedrijfs‑kleurpalet gebruikt, stel `shadow.color` dan in op een kleur uit dat palet voor een samenhangende uitstraling.

## Conclusie

Je weet nu hoe je **een leeg Word‑document** in Python maakt, **schaduw aan een vorm toevoegt**, **een schaduweffect toepast**, en **de schaduw‑opaciteit wijzigt** om een gepolijste visuele stijl te bereiken. Het volledige voorbeeld laat een minimaal maar functioneel werkproces zien dat kan worden uitgebreid voor complexere scenario’s, zoals meerdere vormen, verloopschaduwen of dynamische opaciteit op basis van gebruikersinvoer.

### Wat is de volgende stap?

* Verken **add shadow to shape** met verschillende `ShapeType`‑waarden (bijv. `ELLIPSE`, `CLOUD`).  
* Combineer schaduwen met andere opmaakopties zoals bevels of reflecties.  
* Automatiseer bulk‑verwerking van bestaande documenten om consistente schaduw‑styling toe te passen over een reeks rapporten.

Voel je vrij om met de parameters te experimenteren en deze techniek te integreren in je eigen document‑generatie‑pijplijnen. Veel programmeerplezier!

## Wat moet je hierna leren?

De volgende tutorials behandelen nauw verwante onderwerpen die voortbouwen op de technieken die in deze gids worden getoond. Elke bron bevat volledige werkende code‑voorbeelden met stap‑voor‑stap‑uitleg om je te helpen extra API‑functies onder de knie te krijgen en alternatieve implementatie‑benaderingen in je eigen projecten te verkennen.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}