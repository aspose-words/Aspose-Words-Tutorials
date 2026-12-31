---
category: general
date: 2026-12-31
description: Apprenez à créer un document Word vierge, à regrouper des formes et à
  les masquer à l’aide de Java. Ce guide couvre le regroupement et le masquage des
  formes dans Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to hide shapes
- how to group shapes
language: fr
lastmod: 2026-12-31
og_description: Créez un document Word vierge, regroupez les formes et masquez‑les
  avec Java. Suivez ce tutoriel complet pour maîtriser la gestion des formes dans
  Aspose.Words.
og_image_alt: Screenshot of a Java editor showing code that creates a blank Word document
  and groups hidden shapes
og_title: Créer un document Word vierge et gérer les formes en Java – guide étape
  par étape
schemas:
- author: Aspose
  dateModified: '2026-12-31'
  description: Learn how to create a blank Word document, group shapes, and hide them
    using Java. This guide covers shape grouping and hiding in Aspose.Words.
  headline: How to create a blank Word document and manipulate shapes with Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Comment créer un document Word vierge et manipuler les formes avec Java
url: /fr/java/images-shapes/how-to-create-a-blank-word-document-and-manipulate-shapes-wi/
---

# Comment créer un document Word vierge et manipuler des formes avec Java

Si vous devez **créer un document Word vierge** qui contiendra plus tard des graphiques personnalisés, ce tutoriel vous montre exactement comment procéder. Vous verrez comment regrouper plusieurs objets de dessin, masquer le groupe entier, puis enregistrer le résultat sous forme de fichier `.docx` — le tout avec Java et Aspose.Words.

En plus de l'objectif principal, nous aborderons **comment regrouper des formes** et **comment masquer des formes** afin qu'elles n'apparaissent pas à l'ouverture du document. À la fin de ce guide, vous disposerez d'un extrait de code réutilisable que vous pourrez intégrer à n'importe quel projet Java.

## Prerequisites

Avant de commencer, assurez-vous d'avoir :

| Exigence | Raison |
|----------|--------|
| Java 17 ou version ultérieure | Les dernières fonctionnalités du langage et de meilleures performances |
| Aspose.Words for Java 24.10 (ou plus récent) | Fournit les API `Document`, `DocumentBuilder`, `GroupShape` et `Shape` utilisées dans l'exemple |
| Outil de construction Maven ou Gradle | Simplifie l'ajout de la dépendance Aspose.Words |
| Un IDE tel qu'IntelliJ IDEA ou Eclipse | Pour une compilation et un débogage faciles |

Ajoutez la dépendance Aspose.Words à votre `pom.xml` si vous utilisez Maven :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
</dependency>
```

Ou à `build.gradle` pour Gradle :

```gradle
implementation 'com.aspose:aspose-words:24.10'
```

## Étape 1 : Créer un document Word vierge

La première étape consiste à instancier un objet `Document` vide. Cet objet représente l'intégralité du fichier Word et commence sans aucun contenu.

```java
// Step 1: Create a new blank document and a builder to edit it
Document doc = new Document();                 // Empty .docx container
DocumentBuilder builder = new DocumentBuilder(doc); // Helper for inserting elements
```

*Pourquoi c'est important* : Un document vierge vous offre une toile propre. Le `DocumentBuilder` simplifie l'insertion de formes, de paragraphes et d'autres nœuds sans naviguer manuellement dans l'arbre du document.

## Étape 2 : Insérer une forme groupée pour contenir d'autres objets de dessin

Une **forme groupée** agit comme un conteneur ; toute forme que vous y ajoutez se déplace et se formate ensemble. C’est le cœur de **comment regrouper des formes** dans Aspose.Words.

```java
// Step 2: Insert a group shape that will contain other drawing objects
// Width = 400 points, Height = 300 points (1 point = 1/72 inch)
GroupShape group = builder.insertGroupShape(400, 300);
```

*Pourquoi c'est important* : Regrouper des formes est utile lorsque vous devez traiter plusieurs graphiques comme une seule unité — par exemple, déplacer un logo et sa légende ensemble.

## Étape 3 : Ajouter une forme rectangle à l'intérieur du groupe

Nous créons maintenant un rectangle, définissons ses dimensions et l'attachons au groupe créé précédemment.

```java
// Step 3: Create a rectangle shape, set its size, and add it to the group
Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
rectangle.setWidth(200);   // 200 points ≈ 2.78 inches
rectangle.setHeight(100);  // 100 points ≈ 1.39 inches
group.appendChild(rectangle); // Place rectangle inside the group
```

*Pourquoi c'est important* : En ajoutant le rectangle au `GroupShape`, il hérite de la visibilité et du positionnement du groupe. Vous pouvez ajouter autant de formes que nécessaire — lignes, images, zones de texte — en utilisant la même méthode `appendChild`.

## Étape 4 : Masquer le groupe entier afin qu'il ne soit pas visible à l'ouverture du document

Parfois, vous devez stocker des métadonnées ou des graphiques de substitution qui doivent rester invisibles jusqu'à une étape ultérieure. C’est l’essence de **comment masquer des formes**.

```java
// Step 4: Hide the entire group so it is not visible when the document opens
group.setHidden(true);
```

*Pourquoi c'est important* : Définir `Hidden` à `true` marque le groupe comme invisible dans l'interface Word. Les données de la forme restent dans le fichier, vous permettant de le rendre visible par programme plus tard si nécessaire.

## Étape 5 : Enregistrer le document sur le disque

Enfin, persistez le document à l'emplacement de votre choix. Le fichier contiendra la forme groupée masquée.

```java
// Step 5: Save the document with the group shape
String outputPath = "output/GroupShapeExample.docx";
doc.save(outputPath);
System.out.println("Document saved to " + outputPath);
```

*Pourquoi c'est important* : L'enregistrement finalise toutes les modifications. Le dossier `output` doit exister ou vous pouvez le créer programmaticalement avec `new File("output").mkdirs();`.

## Exemple complet et exécutable

En rassemblant tous les éléments, voici un programme Java autonome que vous pouvez compiler et exécuter directement.

```java
import com.aspose.words.*;

import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class GroupShapeDemo {
    public static void main(String[] args) throws Exception {
        // Ensure output directory exists
        Path outDir = Path.of("output");
        if (!Files.exists(outDir)) {
            Files.createDirectory(outDir);
        }

        // 1️⃣ Create a blank document and a builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Insert a group shape (400x300 points)
        GroupShape group = builder.insertGroupShape(400, 300);

        // 3️⃣ Create a rectangle (200x100 points) and add it to the group
        Shape rectangle = new Shape(doc, ShapeType.RECTANGLE);
        rectangle.setWidth(200);
        rectangle.setHeight(100);
        group.appendChild(rectangle);

        // 4️⃣ Hide the whole group
        group.setHidden(true);

        // 5️⃣ Save the file
        String outputFile = outDir.resolve("GroupShapeExample.docx").toString();
        doc.save(outputFile);
        System.out.println("Document successfully created at: " + outputFile);
    }
}
```

**Sortie attendue**

Lorsque vous ouvrez `GroupShapeExample.docx` dans Microsoft Word, le document apparaît complètement vide car la forme groupée est masquée. Si vous inspectez le fichier avec le « Panneau de sélection » de Word (`Accueil → Modification → Sélectionner → Panneau de sélection…`), vous verrez un groupe masqué nommé « GroupShape ». Décochez l'icône en forme d’œil pour révéler le rectangle.

## Questions fréquentes et gestion des cas limites

| Question | Réponse |
|----------|--------|
| *Puis-je rendre le groupe visible plus tard ?* | Oui. Récupérez le groupe via `doc.getChildNodes(NodeType.GROUP_SHAPE, true)` et appelez `setHidden(false)`. |
| *Et si j'ai besoin de plusieurs formes dans le même groupe ?* | Appelez `group.appendChild(otherShape)` pour chaque forme supplémentaire. Tous les enfants partagent la visibilité et la transformation du groupe. |
| *Le drapeau masqué affecte-t-il l'impression ?* | Les formes masquées ne sont **pas** imprimées par défaut, conformément au comportement de Word. |
| *Y a-t-il un impact sur les performances lorsque de nombreux groupes masqués existent ?* | Minimal. Les nœuds masqués font toujours partie de l'arbre du document, mais ils n'augmentent pas de façon notable le temps de rendu. |
| *Puis-je définir d'autres propriétés (par ex., rotation) sur le groupe ?* | Absolument. Utilisez `group.setRotation(double angle)` ou `group.setLeft(double x)`, `group.setTop(double y)` pour repositionner ou faire pivoter le groupe entier. |

## Astuces professionnelles

- **Utilisez des noms descriptifs** : Assignez un nom significatif au groupe (`group.setName("LogoGroup")`) pour faciliter la récupération ultérieure.
- **Masquer/afficher en lot** : Si vous devez basculer la visibilité de plusieurs groupes, parcourez-les et définissez `Hidden` en une seule passe pour réduire le nombre d'appels API.
- **Combiner avec des signets** : Associez des groupes masqués à des signets pour créer des modèles interactifs qui peuvent être révélés programmatiquement en fonction des entrées utilisateur.

## Prochaines étapes

Maintenant que vous avez maîtrisé **créer un document Word vierge**, **comment regrouper des formes**, et **comment masquer des formes**, vous pouvez explorer :

- Ajouter des images à une forme groupée (`ShapeType.IMAGE`).
- Appliquer des bordures et des couleurs de remplissage aux formes pour des visuels plus riches.
- Utiliser le **Panneau de sélection** programmatiquement pour lister tous les objets masqués.
- Convertir le `.docx` résultant en PDF tout en préservant les éléments masqués (utilisez `doc.save("output.pdf")`).

Ces extensions vous permettent de créer des modèles de documents sophistiqués, des générateurs de rapports automatisés et des composants d'interface utilisateur dynamiques basés sur Word.

---

*Vous avez appris comment créer un document Word vierge, regrouper des objets de dessin, les masquer et enregistrer le fichier avec Java. N'hésitez pas à adapter le code à vos propres scénarios d'automatisation, et partagez vos résultats dans les commentaires !*

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment créer un document Word vierge et regrouper des formes en Java](/words/english/java/images-shapes/how-to-create-a-blank-word-document-and-group-shapes-in-java/)
- [Comment créer et insérer des formes ellipse et rectangle à l'intérieur d'une forme groupée dans un document Word en utilisant Aspose.Words](/words/english/java/images-shapes/how-to-insert-ellipse-and-rectangle-shapes-inside-a-group-sh/)
- [Créer un document Word programmatiquement, ajouter et masquer une forme en Java avec Aspose.Words](/words/english/java/images-shapes/create-word-document-programmatically-and-add-a-shape-in-jav/)