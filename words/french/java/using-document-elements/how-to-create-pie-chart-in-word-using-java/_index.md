---
category: general
date: 2026-12-20
description: Comment créer un graphique circulaire dans Word avec Java. Suivez ce
  guide étape par étape pour insérer et formater un graphique circulaire avec Aspose.Words,
  y compris l'explosion des parts.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to create pie chart in word
- Aspose.Words pie chart
- Java insertChart example
- Word document chart API
- chart explosion distance
- format pie chart in Word
language: fr
lastmod: 2026-12-20
og_description: How to create pie chart in Word using Java. This tutorial walks you
  through inserting and formatting a pie chart with Aspose.Words, including exploding
  a slice.
og_image_alt: Screenshot of a Word document displaying a formatted pie chart with
  an exploded slice
og_title: Créer un diagramme circulaire dans Word avec Java – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  headline: How to create pie chart in Word using Java
  type: TechArticle
- description: How to create pie chart in Word using Java. Follow this step‑by‑step
    guide to insert and format a pie chart with Aspose.Words, including slice explosion.
  name: How to create pie chart in Word using Java
  steps:
  - name: Open the generated file in Word.
    text: Open the generated file in Word.
  - name: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
    text: Confirm that the chart appears with the expected size (≈5.5 × 4.2 inches).
  - name: Check that the first slice is visibly separated from the rest (explosion
      effect).
    text: Check that the first slice is visibly separated from the rest (explosion
      effect).
  - name: If you added a title or data labels, verify they display correctly.
    text: If you added a title or data labels, verify they display correctly.
  type: HowTo
tags:
- Aspose.Words
- Java
- Word automation
title: Comment créer un diagramme circulaire dans Word avec Java
url: /fr/java/using-document-elements/how-to-create-pie-chart-in-word-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment créer un diagramme circulaire dans Word avec Java

Créer un diagramme circulaire dans Word avec Java est une exigence courante lorsque vous générez des rapports ou des tableaux de bord de manière programmatique. Dans ce tutoriel, vous apprendrez comment insérer un diagramme circulaire dans un document Word avec **Aspose.Words for Java**, le formater et mettre en évidence une tranche en définissant sa distance d'explosion.

Vous obtiendrez un fichier `.docx` contenant un diagramme circulaire entièrement stylisé, prêt à être ouvert dans Microsoft Word ou tout visualiseur compatible. Aucun ajustement manuel n’est nécessaire après l’exécution du code. Le guide suppose que vous avez des connaissances de base en Java et une version récente d’Aspose.Words (24.10 ou ultérieure) installée.

## Ce dont vous avez besoin

* Java 17 (ou tout JDK pris en charge)
* Aspose.Words for Java 24.10+ – la méthode `setExplosion` a été ajoutée dans cette version
* Un IDE ou un outil de construction (Maven/Gradle) pour gérer le JAR Aspose.Words
* Permission d’écriture dans le répertoire de sortie où le fichier Word sera enregistré

## Étape 1 : Configurer Aspose.Words pour Java

Ajoutez la dépendance Aspose.Words à votre projet. Si vous utilisez Maven, incluez le fragment suivant dans `pom.xml` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>24.10</version>
    <classifier>jdk17</classifier>
</dependency>
```

Pour Gradle, ajoutez :

```gradle
implementation 'com.aspose:aspose-words:24.10:jdk17'
```

Une fois la bibliothèque sur le classpath, vous pouvez importer les classes requises :

```java
import com.aspose.words.*;
```

> **Astuce :** Gardez le JAR Aspose.Words sur votre classpath à l’exécution ; sinon les classes `DocumentBuilder` et `Chart` ne seront pas trouvées.

## Étape 2 : Créer un document Word vierge

Un objet `Document` représente l’ensemble du paquet `.docx`. Commencer avec un document vide vous donne un contrôle total sur le contenu que vous ajoutez.

```java
// Create a new blank document
Document document = new Document();
```

Le constructeur `Document` crée une représentation en mémoire d’un fichier Word. Aucun accès disque n’a lieu à ce stade, ce qui rend l’opération rapide et sûre.

## Étape 3 : Obtenir un DocumentBuilder pour ajouter du contenu

`DocumentBuilder` est l’API principale pour insérer du texte, des tableaux et des graphiques. Il fonctionne comme un curseur qui parcourt le document.

```java
// Obtain a DocumentBuilder for the newly created document
DocumentBuilder builder = new DocumentBuilder(document);
```

Le builder est automatiquement positionné au début de la première section, prêt pour la prochaine commande d’insertion.

## Étape 4 : Insérer un diagramme circulaire avec une taille précise

Aspose.Words fournit la méthode `insertChart`, qui crée un graphique du `ChartType` demandé. La méthode renvoie un objet `Chart` que vous pouvez personnaliser davantage.

```java
// Insert a pie chart that is 400 points wide and 300 points tall
Chart pieChart = builder.insertChart(ChartType.PIE, 400, 300);
```

*Pourquoi cette taille ?* Une largeur de 400 pt (~5,5 po) et une hauteur de 300 pt (~4,2 po) produisent un graphique qui s’insère confortablement sur une page A4 ou Letter standard sans nécessiter de mise à l’échelle supplémentaire.

## Étape 5 : Mettre en évidence une tranche en définissant sa distance d’explosion

La propriété `Explosion` éloigne une tranche du centre du diagramme, attirant ainsi le regard du lecteur sur ce segment. Cette fonctionnalité a été introduite dans Aspose.Words 24.10, assurez‑vous donc d’utiliser cette version ou une version plus récente.

```java
// Emphasize the first slice by exploding it 15 points from the center
pieChart.getSeries().get(0).setExplosion(15);
```

*Comment ça fonctionne :* `getSeries()` renvoie une collection de séries de données ; un diagramme circulaire possède généralement une seule série. `setExplosion(15)` décale la tranche de 15 pt vers l’extérieur, créant ainsi un effet de mise en avant visuel.

### Options de formatage supplémentaires (facultatif)

Vous pouvez personnaliser davantage le graphique en accédant à ses objets `ChartData` et `ChartTitle` :

```java
// Set chart title
pieChart.getTitle().setText("Sales Distribution Q1");

// Add data points (example)
ChartSeries series = pieChart.getSeries().get(0);
series.getDataLabel().setShowCategoryName(true);
series.getDataLabel().setShowPercentage(true);
```

Ces appels ne sont pas obligatoires pour le scénario de base « comment créer un diagramme circulaire dans Word », mais ils illustrent la flexibilité de l’**API de graphiques de documents Word**.

## Étape 6 : Enregistrer le document contenant le diagramme circulaire formaté

Enfin, écrivez le document sur le disque. Choisissez un emplacement où votre processus Java possède les droits d’écriture.

```java
// Save the Word document with the pie chart
String outputPath = "output/PieChart.docx";
document.save(outputPath);
System.out.println("Document saved to: " + outputPath);
```

Lorsque vous ouvrirez `PieChart.docx` dans Microsoft Word, vous verrez un diagramme circulaire dont la première tranche est éclatée de 15 pts, avec un titre et, si vous les avez ajoutés, des libellés de données.

## Vérifier le résultat

1. Ouvrez le fichier généré dans Word.  
2. Confirmez que le graphique apparaît avec la taille attendue (≈5,5 × 4,2 po).  
3. Vérifiez que la première tranche est visiblement séparée du reste (effet d’explosion).  
4. Si vous avez ajouté un titre ou des libellés de données, assurez‑vous qu’ils s’affichent correctement.

Si le graphique est absent ou que la tranche n’est pas éclatée, revérifiez que vous utilisez Aspose.Words 24.10+ et que l’appel `setExplosion` est exécuté après la création du graphique.

## Pièges courants et comment les éviter

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| `NoSuchMethodError` pour `setExplosion` | Utilisation d’une version plus ancienne d’Aspose.Words | Mettre à jour vers la version 24.10 ou ultérieure |
| Le graphique apparaît vide | Aucune série de données ajoutée ou série vide | Remplir la série avec au moins un point de données avant d’appeler `setExplosion` |
| Fichier introuvable lors de l’enregistrement | Le répertoire de sortie n’existe pas ou les permissions d’écriture manquent | Créer le répertoire (`new File("output").mkdirs()`) ou choisir un chemin accessible en écriture |
| Taille du graphique trop grande pour la page | Largeur/hauteur dépassent les marges de la page | Réduire les dimensions (par ex., 350 × 250 pt) ou ajuster les marges de la page |

## Exemple complet, exécutable



## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques présentées dans ce guide. Chaque ressource comprend des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to explode pie slice in Java – Aspose.Words chart tutorial](/words/english/java/using-document-elements/how-to-explode-pie-slice-in-java-aspose-words-chart-tutorial/)
- [How to create pie chart in Word and save docx as PDF](/words/english/java/document-conversion-and-export/how-to-create-pie-chart-in-word-and-save-docx-as-pdf/)
- [How to insert a pie chart into a Word document using Java](/words/english/java/using-document-elements/how-to-insert-a-pie-chart-into-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}