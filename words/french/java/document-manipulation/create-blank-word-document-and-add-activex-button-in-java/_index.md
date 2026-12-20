---
category: general
date: 2026-12-20
description: Créer un document Word vierge en Java avec Aspose.Words et apprendre
  comment insérer un bouton de commande ActiveX, définir les dimensions du bouton
  et enregistrer le fichier.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: fr
lastmod: 2026-12-20
og_description: Create blank Word document in Java using Aspose.Words, then insert
  an ActiveX command button, set its dimensions, and save the result.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Créer un document Word vierge et ajouter un bouton ActiveX en Java
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Créer un document Word vierge et ajouter un bouton ActiveX en Java
url: /fr/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un document Word vierge et ajouter un bouton ActiveX en Java

Si vous devez **créer un document Word vierge** en Java, ce guide vous montre comment le faire avec Aspose.Words. Vous apprendrez également **comment insérer un bouton ActiveX**, configurer sa taille et enregistrer le fichier final. Les étapes fonctionnent avec n'importe quel JDK récent et la version d'essai gratuite d'Aspose.Words for Java.

Créer un fichier Word de façon programmatique vous évite la mise en forme manuelle et permet la génération automatisée de rapports. À la fin de ce tutoriel, vous disposerez d'un fichier `.docx` contenant un bouton de commande ActiveX libellé « Click Me ».

## Prérequis

- Java 17 ou version ultérieure installé
- Maven ou Gradle pour la gestion des dépendances
- Une licence Aspose.Words for Java (ou la version d'évaluation)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Connaissances de base en programmation Java

> **Astuce :** Lorsque vous exécutez l'exemple pour la première fois, Aspose.Words écrit un fichier de licence temporaire. Conservez ce fichier à côté de votre JAR compilé pour éviter les avertissements d'évaluation.

## Créer un document Word vierge avec Aspose.Words

La première étape consiste à instancier un objet `Document`. Un `Document` vide représente un tout nouveau fichier Word qui ne contient aucun paragraphe, tableau ou autre élément.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` fournit une API fluide pour ajouter du contenu, insérer des contrôles et naviguer dans l'arborescence du document. À ce stade, le fichier est encore en mémoire ; rien n'a été écrit sur le disque.

## Comment insérer un bouton ActiveX dans le document Word

Aspose.Words expose la classe `Forms2OleControl` pour travailler avec les contrôles ActiveX hérités. L'appel suivant crée un contrôle **CommandButton** et place le curseur au point d'insertion.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

La méthode `insertForms2OleControl` renvoie un handle que vous pouvez configurer avant d'enregistrer le document. C’est le cœur du **comment insérer un bouton activex** dans un fichier Word en Java.

## Comment définir les dimensions du bouton

Un bouton trop petit ou mal aligné paraît non professionnel. Vous pouvez ajuster sa largeur, sa hauteur et ses coordonnées via les propriétés du contrôle.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Ces quatre lignes répondent de manière fiable à **comment définir les dimensions du bouton**. Les valeurs sont exprimées en points (1 pt = 1/72 pouce), ce qui correspond au système de mesure interne de Word.

## Définir la légende du bouton

Le texte qui apparaît sur le bouton est contrôlé par la propriété `Caption`. Définir une étiquette claire améliore l'utilisabilité.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Vous pouvez remplacer `"Click Me"` par n'importe quelle chaîne adaptée à votre application, comme `"Submit"` ou `"Generate Report"`.

## Enregistrer et vérifier le fichier Word

Enfin, persistez le document sur le disque. Le fichier contiendra la page vierge et le bouton ActiveX nouvellement inséré.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Après avoir exécuté le programme, ouvrez `output/CommandButton.docx` dans Microsoft Word. Vous devriez voir une seule page avec un bouton positionné aux coordonnées que vous avez spécifiées. Cliquer sur le bouton dans Word déclenchera le comportement ActiveX par défaut (qui est généralement une opération nulle à moins d’y associer une macro).

### Résultat attendu

- Un fichier nommé `CommandButton.docx` situé dans le dossier `output`.
- Le document contient une page vierge.
- Un **CommandButton** ActiveX est affiché à (100 pt, 150 pt) avec une taille de 120 pt × 30 pt et la légende « Click Me ».

## Exemple complet et exécutable

Voici le fichier source complet que vous pouvez copier dans votre IDE. Toutes les importations requises sont incluses, et le code suit la structure étape par étape décrite ci-dessus.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Questions fréquentes et cas particuliers

| Question | Réponse |
|----------|--------|
| **Le bouton fonctionnera-t-il sur toutes les versions de Word ?** | Le CommandButton est un contrôle ActiveX hérité pris en charge par les versions de bureau de Word sous Windows. Il n'apparaît pas dans Word pour macOS ou Word Online. |
| **Puis-je ajouter une macro de gestion du clic programmatiquement ?** | Aspose.Words n'intègre pas de code VBA. Vous devez ajouter une macro manuellement ou via le modèle d'objet Word après la génération du document. |
| **Et si j'ai besoin d'un type de contrôle différent ?** | Remplacez `Forms2OleControlType.COMMAND_BUTTON` par toute autre valeur d'énumération, comme `CHECK_BOX` ou `OPTION_BUTTON`. |
| **Comment changer la police ou la couleur du bouton ?** | Utilisez les méthodes `setFontName`, `setFontSize` et `setForeColor` sur l'objet `Forms2OleControl`. |
| **Existe-t-il un moyen d'insérer le bouton dans un document existant ?** | Chargez le fichier existant avec `new Document("Existing.docx")` puis suivez les mêmes étapes d'insertion. |

## Prochaines étapes

- Explorez les techniques **create word document java** pour ajouter des tableaux, des images et du texte formaté.
- Combinez le bouton avec une macro VBA pour exécuter des actions personnalisées lorsque l'utilisateur clique dessus.
- Utilisez la fonction de publipostage d'Aspose.Words pour générer des lettres personnalisées incluant des contrôles ActiveX.
- Pour des solutions multiplateformes, envisagez d'utiliser les contrôles de contenu (`StructuredDocumentTag`) à la place d'ActiveX, qui sont pris en charge dans Word sur le web.

---

En suivant ce tutoriel, vous savez maintenant comment **créer un document Word vierge**, **insérer un bouton de commande ActiveX**, et **définir les dimensions du bouton** en Java. Cette approche fonctionne avec n'importe quel JDK récent et vous offre un contrôle programmatique complet sur les fichiers Word, permettant la génération automatisée de documents pour les rapports, formulaires et modèles interactifs.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités d'API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}