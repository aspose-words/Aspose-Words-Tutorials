---
category: general
date: 2026-12-20
description: Créer une forme rectangulaire dans un document Word à l’aide de Java,
  puis regrouper les formes dans Word, ajouter une forme de ligne, définir la couleur
  de remplissage et définir la couleur du trait.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create rectangle shape
- group shapes in word
- add line shape
- set fill color
- set line color
language: fr
lastmod: 2026-12-20
og_description: Créer une forme rectangulaire dans un document Word à l'aide de Java,
  puis regrouper les formes dans Word, ajouter une forme de ligne, définir la couleur
  de remplissage et définir la couleur du trait.
og_image_alt: Screenshot of a Word document containing a grouped rectangle and line
  shape created with Java
og_title: Créer une forme rectangulaire et regrouper des formes dans Word avec Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create rectangle shape in a Word document using Java, then group shapes
    in Word, add line shape, set fill color, and set line color.
  headline: Create rectangle shape and group shapes in Word with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Create rectangle shape and group shapes in Word with Java
url: /fr/java/images-shapes/create-rectangle-shape-and-group-shapes-in-word-with-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer une forme rectangulaire et regrouper des formes dans Word avec Java

Si vous devez **créer une forme rectangulaire** dans un document Word à l’aide de Java, ce guide vous montre exactement comment faire. Vous apprendrez également à **regrouper des formes dans Word**, **ajouter une forme de ligne**, **définir la couleur de remplissage** et **définir la couleur de la ligne** — le tout dans un exemple complet et exécutable.

Travailler avec Word de manière programmatique ressemble souvent à jongler avec de nombreux petits objets. Ce tutoriel élimine les approximations en vous guidant pas à pas, depuis l’initialisation du document jusqu’à l’enregistrement du fichier final. À la fin, vous disposerez d’un fichier `.docx` contenant un rectangle et une ligne, tous deux encapsulés dans un `GroupShape`.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Java 17 (ou tout JDK récent) installé.
* La bibliothèque Aspose.Words for Java ajoutée à votre projet (coordonnées Maven Central : `com.aspose:aspose-words:23.12`).
* Une connaissance de base de la syntaxe Java et de la programmation orientée objet.

Aucun outil supplémentaire n’est requis ; le code s’exécute sur n’importe quelle plateforme supportant Java.

## Étape 1 : Créer une forme rectangulaire avec DocumentBuilder

La première tâche consiste à créer un document vierge et à y insérer un rectangle. Le rectangle fera ensuite partie d’une forme groupée.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Initialize a new empty document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Insert a rectangle shape (300 × 200 points) as a container
        // This container will later hold the rectangle and the line.
        GroupShape group = builder.insertGroupShape(300, 200);
```

*Pourquoi cette étape est importante :* `DocumentBuilder` fournit une API de haut niveau pour insérer des objets directement dans le flux du document. En créant d’abord un `GroupShape`, vous vous assurez que le rectangle et la ligne partagent le même espace de coordonnées, rendant le positionnement ultérieur prévisible.

## Étape 2 : Regrouper des formes dans Word à l’aide d’un GroupShape

Un `GroupShape` agit comme une toile pouvant contenir plusieurs formes enfants. Ajouter le rectangle au groupe le maintient organisé et permet des transformations collectives (par ex., déplacer les deux formes ensemble).

```java
        // Create a rectangle shape
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);          // Width in points
        rectangle.setHeight(80);          // Height in points
        rectangle.setLeft(10);            // X‑offset inside the group
        rectangle.setTop(10);             // Y‑offset inside the group

        // Add the rectangle to the group
        group.appendChild(rectangle);
```

*Astuce :* Ajustez `setLeft` et `setTop` pour positionner le rectangle exactement où vous le souhaitez à l’intérieur du groupe.

## Étape 3 : Ajouter une forme de ligne au groupe

Nous insérons maintenant une ligne qui partagera le même système de coordonnées que le rectangle. Cela montre comment **ajouter une forme de ligne** à une collection groupée.

```java
        // Create a line shape
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);               // Length of the line
        line.setHeight(0);                // Height is zero for a straight line
        line.setLeft(120);                // Position it to the right of the rectangle
        line.setTop(40);                  // Align vertically with the rectangle

        // Add the line to the same group
        group.appendChild(line);
```

*Pourquoi cela fonctionne :* L’apparence visuelle d’une ligne est définie par sa largeur et les propriétés `LineFormat`, pas par sa hauteur. En définissant la hauteur à `0`, la ligne reste parfaitement horizontale.

## Étape 4 : Définir la couleur de remplissage du rectangle

Un rectangle sans remplissage est invisible sur une page blanche. Utilisez **set fill color** pour le faire ressortir.

```java
        // Apply a light gray fill to the rectangle
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
```

*Note pratique :* `java.awt.Color` propose un large éventail de couleurs prédéfinies. Vous pouvez également créer des couleurs personnalisées avec `new Color(r, g, b)`.

## Étape 5 : Définir la couleur de la ligne

De même, une ligne a besoin d’une couleur de trait pour être visible. Cette étape montre **set line color**.

```java
        // Set the line's stroke color to blue
        line.getLineFormat().setColor(java.awt.Color.BLUE);
```

*Astuce :* `LineFormat` contrôle non seulement la couleur mais aussi le style de tiret, l’épaisseur et les extrémités. N’hésitez pas à explorer `setWeight`, `setDashStyle`, etc., pour des visuels plus riches.

## Étape 6 : Enregistrer le document avec les formes groupées

Enfin, écrivez le document sur le disque. Le fichier résultant contient le rectangle et la ligne, tous deux à l’intérieur d’un même groupe.

```java
        // Save the document to the desired location
        doc.save("GroupShapeDemo.docx");
    }
}
```

**Résultat attendu :** L’ouverture de `GroupShapeDemo.docx` dans Microsoft Word affiche un rectangle gris clair et une ligne horizontale bleue, tous deux sélectionnables comme un seul objet groupé. Vous pouvez les déplacer, redimensionner ou faire pivoter ensemble, ce qui est idéal pour créer des diagrammes complexes de façon programmatique.

## Exemple complet, exécutable

Voici le programme complet sans aucune partie omise. Copiez‑le dans un fichier `InsertGroupShapeDemo.java`, ajoutez la dépendance Aspose.Words, puis exécutez‑le.

```java
import com.aspose.words.*;

public class InsertGroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // Step 2: Insert a GroupShape that will act as a container
        GroupShape group = builder.insertGroupShape(300, 200);

        // Step 3: Create a rectangle, configure its size, position and fill
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(100);
        rectangle.setHeight(80);
        rectangle.setLeft(10);
        rectangle.setTop(10);
        rectangle.setFillColor(java.awt.Color.LIGHT_GRAY);
        group.appendChild(rectangle);

        // Step 4: Create a line, set its dimensions, position and color
        Shape line = new Shape(doc, ShapeType.LINE);
        line.setWidth(200);
        line.setHeight(0);
        line.setLeft(120);
        line.setTop(40);
        line.getLineFormat().setColor(java.awt.Color.BLUE);
        group.appendChild(line);

        // Step 5: Save the document
        doc.save("GroupShapeDemo.docx");
    }
}
```

Exécutez le programme avec :

```bash
javac -cp "aspose-words-23.12.jar" InsertGroupShapeDemo.java
java -cp ".:aspose-words-23.12.jar" InsertGroupShapeDemo
```

Le fichier `GroupShapeDemo.docx` généré sera placé dans le répertoire courant.

## Questions fréquentes et cas particuliers

| Question | Réponse |
|----------|---------|
| **Puis‑je ajouter plus de deux formes ?** | Oui. Appelez `group.appendChild(yourShape)` pour chaque forme supplémentaire. |
| **Que faire si j’ai besoin d’un groupe pivoté ?** | Après avoir créé le groupe, utilisez `group.setRotationAngle(angleInDegrees)` pour faire pivoter l’ensemble de la collection. |
| **Existe‑t‑il une limite à la taille du groupe ?** | La taille du groupe est définie par les dimensions que vous passez à `insertGroupShape(width, height)`. Augmentez ces valeurs si vos formes dépassent les limites actuelles. |
| **Comment modifier la bordure du rectangle ?** | Utilisez `rectangle.getLineFormat().setColor(Color.BLACK)` et `rectangle.getLineFormat().setWeight(1.0)` pour définir la couleur et l’épaisseur de la bordure. |
| **Quelle version d’Aspose.Words est requise ?** | Le code fonctionne avec Aspose.Words for Java 23.12 et ultérieur ; les versions antérieures peuvent avoir des signatures de méthodes différentes. |

## Conclusion

Vous avez appris à **créer une forme rectangulaire** dans un document Word avec Java, à **regrouper des formes dans Word**, à **ajouter une forme de ligne**, à **définir la couleur de remplissage** et à **définir la couleur de la ligne**. Cet exemple de bout en bout vous fournit une base solide pour créer des documents Word plus riches de manière programmatique.

Ensuite, envisagez d’explorer :

* **Appliquer du texte aux formes** (`Shape.setText`).
* **Utiliser `ShapeType.OVAL` ou `ShapeType.PICTURE`** pour plus de variété visuelle.
* **Exporter le document en PDF** (`doc.save("output.pdf", SaveFormat.PDF)`).

N’hésitez pas à expérimenter avec différentes couleurs, tailles et transformations de groupe pour répondre à vos besoins de reporting ou de génération de diagrammes. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques présentées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités supplémentaires de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Add rectangle shape and group shapes in Java](/words/english/java/images-shapes/add-rectangle-shape-and-group-shapes-in-java/)
- [How to create and insert ellipse and rectangle shapes inside a group shape in a Word document using Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Create word document java – hide shape and set fill color](/words/english/java/images-shapes/create-word-document-java-hide-shape-and-set-fill-color/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}