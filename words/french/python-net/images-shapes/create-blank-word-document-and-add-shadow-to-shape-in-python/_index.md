---
category: general
date: 2026-12-01
description: Créer un document Word vierge en Python, puis apprendre à ajouter une
  ombre à une forme, appliquer l'effet d'ombre et modifier l'opacité de l'ombre pour
  des documents soignés.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: fr
lastmod: 2026-12-01
og_description: Créer un document Word vierge en Python, puis ajouter une ombre à
  une forme, appliquer l'effet d'ombre et modifier l'opacité de l'ombre pour des documents
  soignés.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Créer un document Word vierge et ajouter une ombre à une forme en Python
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
title: Créer un document Word vierge et ajouter une ombre à une forme en Python
url: /fr/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un document Word vierge et ajouter une ombre à une forme en Python

Si vous devez **créer un document Word vierge** avec Aspose.Words for Python, ce guide vous montre les étapes exactes. Vous découvrirez également **comment ajouter une ombre** à une forme, **appliquer un effet d’ombre**, et **modifier l’opacité de l’ombre** pour un rendu professionnel.

Un document vierge est la toile de fond de chaque tâche d’automatisation Word. À la fin de ce tutoriel, vous serez capable de générer un `.docx` vide, d’insérer une forme et de personnaliser l’apparence de son ombre — le tout en quelques lignes de code Python.

## Ce dont vous aurez besoin

* Python 3.8 ou plus récent.  
* Le package `aspose-words` (`pip install aspose-words`).  
* Une connaissance de base de la programmation Python.  
* Un IDE ou un éditeur de texte de votre choix.  

Ces prérequis garantissent que le code s’exécute sans configuration supplémentaire.

## Créer un document Word vierge – configuration initiale

La première étape consiste à instancier un objet `Document` vide. Cet objet représente un fichier Word complètement vierge que vous pourrez ensuite remplir avec du contenu.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` crée une représentation en mémoire d’un fichier `.docx` sans paragraphes, tableaux ou formes. Partir d’une page blanche garantit que tout formatage que vous ajoutez est entièrement sous votre contrôle.

## Ajouter une forme au document

Une ombre ne peut être appliquée qu’à un objet de dessin. Ici, nous insérons une forme rectangulaire simple sur la première page.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` fournit une API pratique pour insérer des objets. La forme devient le premier enfant de l’arbre de nœuds du document, ce qui est requis pour l’étape suivante qui récupère la forme.

## Comment ajouter une ombre à une forme

Nous localisons maintenant la forme que nous venons d’ajouter et activons son ombre. L’objet `ShadowFormat` contrôle chaque aspect visuel de l’ombre.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Définir `visible` à `True` active l’ombre. Si le document ne contient aucune forme, `get_child` lèvera une erreur ; assurez‑vous donc qu’une forme existe avant d’appeler cette méthode (comme nous l’avons fait à l’étape précédente).

## Appliquer les paramètres de l’effet d’ombre

L’apparence d’une ombre est définie par le décalage, le rayon de flou et la couleur. Ajuster ces valeurs vous permet de reproduire un éclairage du monde réel.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` et `offset_y` déplacent l’ombre par rapport à la forme.  
* `blur` détermine le degré de flou du bord de l’ombre.  
* `color` vous permet de choisir n’importe quelle valeur RGB ; le noir est une valeur par défaut courante.  

Ces paramètres constituent ensemble la logique **apply shadow effect** dont vous avez besoin pour la plupart des documents.

## Modifier l’opacité de l’ombre pour un rendu finement ajusté

L’opacité contrôle la transparence de l’ombre. Une valeur de `0` est totalement transparente, tandis que `1` est complètement opaque.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

En ajustant `opacity`, vous pouvez créer des indices de profondeur subtils ou des ombres audacieuses et dramatiques. Cela complète la partie **change shadow opacity** du tutoriel.

## Enregistrer le document

Après avoir configuré l’ombre, écrivez le document sur le disque. Vous pouvez ouvrir le fichier résultant dans Microsoft Word pour vérifier l’effet.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Lorsque vous ouvrez *ShadowShape.docx*, vous verrez une page blanche contenant un rectangle avec une ombre douce, semi‑transparente, décalée de 5 pt dans les deux directions.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Résultat de la création d'un document Word vierge avec une forme comportant un effet d'ombre"}

*L'image ci‑dessus montre le résultat final : une forme rectangulaire avec une ombre visible appliquée.*

## Exemple complet exécutable

Assembler toutes les étapes vous fournit un script autonome que vous pouvez exécuter immédiatement.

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

**Résultat attendu :** Un fichier nommé *ShadowShape.docx* contenant une seule page avec un rectangle qui projette une ombre à 50 % d’opacité, floue, décalée de 5 pt.

## Pièges courants et conseils de bonnes pratiques

* **Shape existence :** Ajoutez toujours une forme avant d’essayer d’accéder à son `shadow_format`. Tenter de récupérer une forme inexistante lève une `ValueError`.  
* **Units :** Les décalages et le flou sont mesurés en points (1 pt = 1/72 in). Ajustez ces nombres en fonction de la mise en page finale du document.  
* **Performance :** Activer les ombres sur de nombreuses formes peut augmenter la taille du fichier. Utilisez‑les avec parcimonie pour les titres ou les graphiques d’appel.  
* **Color consistency :** Si votre document utilise une palette de couleurs d’entreprise, définissez `shadow.color` pour correspondre à la palette afin d’obtenir un rendu cohérent.  

## Conclusion

Vous savez maintenant comment **créer un document Word vierge** en Python, **ajouter une ombre à une forme**, **appliquer un effet d’ombre**, et **modifier l’opacité de l’ombre** pour obtenir un style visuel soigné. L’exemple complet montre un flux de travail minimal mais fonctionnel qui peut être étendu à des scénarios plus complexes tels que plusieurs formes, des ombres dégradées, ou une opacité dynamique basée sur l’entrée de l’utilisateur.

### Et après ?

* Explorez **add shadow to shape** avec différentes valeurs `ShapeType` (par ex., `ELLIPSE`, `CLOUD`).  
* Combinez les ombres avec d’autres options de formatage comme les biseaux ou les reflets.  
* Automatisez le traitement en masse de documents existants pour ajouter un style d’ombre cohérent à l’ensemble d’une suite de rapports.  

N’hésitez pas à expérimenter avec les paramètres et à intégrer cette technique dans vos propres pipelines de génération de documents. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer un document Word vierge et ajouter une ombre à une forme – Guide complet Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Comment ajouter une ombre à une forme Word avec Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Ajouter une ombre à une forme dans Word avec Python – Guide complet](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}