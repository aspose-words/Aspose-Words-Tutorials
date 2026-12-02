---
category: general
date: 2026-12-01
description: Vytvořte prázdný dokument Word v Pythonu, poté se naučte, jak přidat
  stín k tvaru, aplikovat efekt stínu a změnit neprůhlednost stínu pro vylepšené dokumenty.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: cs
lastmod: 2026-12-01
og_description: Vytvořte prázdný dokument Word v Pythonu, poté přidejte stín k tvaru,
  aplikujte efekt stínu a změňte neprůhlednost stínu pro vylepšené dokumenty.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Vytvořte prázdný dokument Word a přidejte stín k tvaru v Pythonu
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
title: Vytvořte prázdný dokument Word a přidejte stín k tvaru v Pythonu
url: /cs/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Vytvořte prázdný dokument Word a přidejte stín k tvaru v Pythonu

Pokud potřebujete **vytvořit prázdný dokument Word** pomocí Aspose.Words pro Python, tento průvodce vám ukáže přesné kroky. Také se dozvíte **jak přidat stín** k tvaru, **aplikovat efekt stínu** a **změnit neprůhlednost stínu** pro profesionální vzhled.

Prázdný dokument je plátnem pro každý úkol automatizace Wordu. Na konci tohoto tutoriálu budete schopni vygenerovat prázdný `.docx`, vložit tvar a přizpůsobit vzhled jeho stínu — vše pomocí několika řádků Python kódu.

## Co budete potřebovat

* Python 3.8 nebo novější.
* Balíček `aspose-words` (`pip install aspose-words`).
* Základní znalost programování v Pythonu.
* IDE nebo textový editor dle vašeho výběru.

Tyto předpoklady zaručují, že kód poběží bez další konfigurace.

## Vytvoření prázdného dokumentu Word – počáteční nastavení

Prvním krokem je vytvořit prázdný objekt `Document`. Tento objekt představuje zcela prázdný soubor Word, který můžete později naplnit obsahem.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` vytvoří v‑paměti reprezentaci souboru `.docx` bez odstavců, tabulek ani tvarů. Začít s čistým listem zajišťuje, že veškeré formátování, které přidáte, bude plně pod vaší kontrolou.

## Přidání tvaru do dokumentu

Stín lze použít pouze na kreslicí objekt. Zde vložíme jednoduchý obdélníkový tvar na první stránku.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` poskytuje pohodlné API pro vkládání objektů. Tvar se stane prvním potomkem stromu uzlů dokumentu, což je vyžadováno pro další krok, který získá tvar.

## Jak přidat stín k tvaru

Nyní najdeme tvar, který jsme právě přidali, a povolíme jeho stín. Objekt `ShadowFormat` řídí každý vizuální aspekt stínu.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Nastavení `visible` na `True` zapne stín. Pokud dokument neobsahuje žádné tvary, `get_child` vyvolá chybu; proto se ujistěte, že tvar existuje, než tuto metodu zavoláte (jako jsme to udělali v předchozím kroku).

## Nastavení efektu stínu

Vzhled stínu je definován posunem, poloměrem rozostření a barvou. Úpravou těchto hodnot můžete napodobit reálné osvětlení.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` a `offset_y` posouvají stín relativně k tvaru.
* `blur` určuje, jak rozmazaný je okraj stínu.
* `color` vám umožňuje zvolit libovolnou RGB hodnotu; černá je běžná výchozí hodnota.

Tyto parametry společně tvoří logiku **aplikace efektu stínu**, kterou potřebujete pro většinu dokumentů.

## Změna neprůhlednosti stínu pro jemné doladění vzhledu

Neprůhlednost řídí, jak průhledný stín vypadá. Hodnota `0` je zcela průhledná, zatímco `1` je úplně neprůhledná.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Úpravou `opacity` můžete vytvořit jemné náznaky hloubky nebo výrazné, dramatické stíny. Tím je dokončena část **změna neprůhlednosti stínu** tutoriálu.

## Uložení dokumentu

Po nastavení stínu zapište dokument na disk. Výsledný soubor můžete otevřít v Microsoft Wordu a ověřit efekt.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Když otevřete *ShadowShape.docx*, uvidíte prázdnou stránku obsahující obdélník s měkkým, poloprůhledným stínem posunutým o 5 pt v obou směrech.

![Výsledek vytvoření prázdného dokumentu Word s tvarem obsahujícím efekt stínu](https://example.com/placeholder-image.png){: .center-image alt="Výsledek vytvoření prázdného dokumentu Word s tvarem obsahujícím efekt stínu"}

*Obrázek výše ukazuje finální výstup: obdélníkový tvar s viditelným aplikovaným stínem.*

## Kompletní spustitelný příklad

Spojením všech kroků dohromady získáte samostatný skript, který můžete spustit okamžitě.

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

**Očekávaný výstup:** Soubor pojmenovaný *ShadowShape.docx* obsahující jednu stránku s obdélníkem, který vrhá 50 % neprůhledný, rozostřený stín posunutý o 5 pt.

## Časté úskalí a tipy pro osvědčené postupy

* **Existence tvaru:** Vždy přidejte tvar před tím, než se pokusíte přistoupit k jeho `shadow_format`. Pokus o získání neexistujícího tvaru vyvolá `ValueError`.
* **Jednotky:** Posuny a rozostření jsou měřeny v bodech (1 pt = 1/72 in). Přizpůsobte tyto hodnoty podle rozvržení finálního dokumentu.
* **Výkon:** Povolení stínů na mnoha tvarech může zvýšit velikost souboru. Používejte je střídmě pro nadpisy nebo zvýrazňovací grafiku.
* **Barevná konzistence:** Pokud váš dokument používá firemní paletu barev, nastavte `shadow.color` tak, aby odpovídala paletě pro jednotný vzhled.

## Závěr

Nyní víte, jak **vytvořit prázdný dokument Word** v Pythonu, **přidat stín k tvaru**, **aplikovat efekt stínu** a **změnit neprůhlednost stínu**, abyste dosáhli vyleštěného vizuálního stylu. Kompletní příklad ukazuje minimální, ale funkční pracovní postup, který lze rozšířit pro složitější scénáře, jako jsou více tvarů, gradientní stíny nebo dynamická neprůhlednost na základě vstupu uživatele.

### Co dál?

* Prozkoumejte **přidání stínu k tvaru** s různými hodnotami `ShapeType` (např. `ELLIPSE`, `CLOUD`).
* Kombinujte stíny s dalšími možnostmi formátování, jako jsou zkosení nebo odrazy.
* Automatizujte hromadné zpracování existujících dokumentů pro přidání konzistentního stylu stínů napříč sadou reportů.

Neváhejte experimentovat s parametry a integrovat tuto techniku do vlastních pipeline pro generování dokumentů. Šťastné programování!

## Co byste se měli naučit dál?

Následující tutoriály pokrývají úzce související témata, která staví na technikách předvedených v tomto průvodci. Každý zdroj obsahuje kompletní funkční ukázky kódu s podrobnými vysvětleními, které vám pomohou zvládnout další funkce API a prozkoumat alternativní přístupy k implementaci ve vašich projektech.

- [Vytvořit prázdný dokument Word a přidat stín k tvaru – kompletní průvodce v Pythonu](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Jak přidat stín k tvaru Wordu pomocí Pythonu](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Přidat stín k tvaru ve Wordu s Pythonem – kompletní průvodce](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}