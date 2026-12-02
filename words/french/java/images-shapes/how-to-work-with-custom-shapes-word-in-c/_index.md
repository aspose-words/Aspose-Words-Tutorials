---
category: general
date: 2026-12-01
description: Apprenez à utiliser les formes personnalisées Word en C# pour insérer
  une forme rectangle, regrouper plusieurs formes et masquer une forme Word dans un
  document Word.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- custom shapes word
- how to group shapes
- insert rectangle shape
- group multiple shapes
- hide word shape
language: fr
lastmod: 2026-12-01
og_description: Custom shapes word en C# vous permet d’insérer une forme rectangle,
  de regrouper plusieurs formes et de masquer la forme Word avec quelques lignes de
  code.
og_image_alt: Screenshot showing custom shapes word grouped and hidden in a Word document
og_title: Formes personnalisées Word en C# – insérer, grouper et masquer les formes
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  headline: How to work with custom shapes word in C#
  type: TechArticle
- description: Learn how to use custom shapes word in C# to insert rectangle shape,
    group multiple shapes, and hide word shape in a Word document.
  name: How to work with custom shapes word in C#
  steps:
  - name: Adding more than two shapes
    text: You can append any number of shapes to a `GroupShape`. Just call `groupShape.AppendChild`
      for each new shape. Keep in mind that each child must be created with the same
      `DocumentBuilder` instance; otherwise, you’ll receive an `ArgumentException`.
  - name: Changing visibility after saving
    text: If you need to reveal a hidden shape later, load the document, locate the
      group, and set `Hidden = false`.
  - name: Positioning shapes relative to text
    text: By default, inserted shapes are anchored to the paragraph where the builder
      is positioned. To anchor them to a specific page or margin, adjust the `RelativeHorizontalPosition`
      and `RelativeVerticalPosition` properties.
  - name: Compatibility with older Word versions
    text: Aspose.Words writes the modern Open XML format, which Word 2007 and later
      can read. If you need to support Word 2003, save the document as `.doc` instead
      of `.docx`. The shape APIs remain the same.
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Comment travailler avec des formes personnalisées Word en C#
url: /fr/java/images-shapes/how-to-work-with-custom-shapes-word-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment travailler avec des formes personnalisées Word en C#

Si vous devez travailler avec des formes personnalisées Word dans un fichier .docx, ce guide vous montre le processus complet. Vous apprendrez comment insérer une forme rectangulaire, regrouper plusieurs formes et masquer une forme Word à l’aide d’Aspose.Words pour .NET.

Créer et gérer des formes dans des documents Word ressemble souvent à une tâche d’interface utilisateur distincte, mais le contrôle programmatique vous offre des résultats répétables et automatisés. Ce tutoriel couvre tout ce dont vous avez besoin, de la configuration du projet à un exemple entièrement exécutable.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* .NET 6.0 SDK ou version ultérieure installé  
* Visual Studio 2022 (ou tout IDE supportant .NET)  
* Une licence Aspose.Words pour .NET (l’essai gratuit suffit pour les tests)  

Vous avez également besoin d’une référence au package NuGet `Aspose.Words` :

```bash
dotnet add package Aspose.Words
```

## Créer des formes personnalisées dans Word avec C#

La première étape consiste à créer un nouvel objet `Document` et un `DocumentBuilder`. Le builder vous fournit des méthodes pour placer des formes n’importe où dans le document.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // Step 1: Create a new document and a DocumentBuilder to edit it.
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);
```

La classe `Document` représente le fichier .docx complet, tandis que `DocumentBuilder` agit comme un curseur qui vous permet d’ajouter des paragraphes, des tableaux et des formes.

## Insérer une forme rectangulaire

Pour illustrer **l’insertion d’une forme rectangulaire**, appelez `InsertShape` avec `ShapeType.Rectangle`. La méthode prend le type de forme ainsi que sa largeur/hauteur en points (1 pt = 1/72 pouce).

```csharp
        // Step 2: Insert a rectangle shape (100 pt × 50 pt).
        Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
        // Optional: give the rectangle a fill color and outline.
        rectangleShape.FillColor = System.Drawing.Color.LightBlue;
        rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;
```

Le rectangle apparaît maintenant sur la page courante. Vous pouvez le déplacer ultérieurement en ajustant ses propriétés `Left` et `Top` si nécessaire.

## Insérer une forme ellipse (facultatif)

Un compagnon fréquent d’un rectangle est une ellipse. Ajouter une ellipse suit le même schéma.

```csharp
        // Insert an ellipse shape (80 pt × 80 pt).
        Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
        ellipseShape.FillColor = System.Drawing.Color.LightCoral;
        ellipseShape.StrokeColor = System.Drawing.Color.Maroon;
```

Les deux formes sont des objets indépendants que vous pouvez manipuler individuellement.

## Regrouper plusieurs formes

Lorsque vous souhaitez traiter plusieurs formes comme une seule unité, vous **regroupez les formes** en créant un `GroupShape`. Le groupe agit comme un conteneur ; toute transformation appliquée au groupe affecte toutes les formes enfants.

```csharp
        // Step 3: Create a group shape and add the rectangle and ellipse.
        GroupShape groupShape = builder.InsertGroupShape();
        groupShape.AppendChild(rectangleShape);
        groupShape.AppendChild(ellipseShape);

        // Position the group on the page (optional).
        groupShape.Left = 100;   // 100 pt from the left margin
        groupShape.Top = 150;    // 150 pt from the top margin
```

À ce stade, le rectangle et l’ellipse sont **regroupés**. Vous pouvez faire pivoter, redimensionner ou déplacer le groupe dans son ensemble.

## Masquer une forme Word

Parfois, vous avez besoin qu’une forme existe dans la structure du document mais reste invisible pour le lecteur. La propriété `Hidden` implémente **le masquage d’une forme Word**.

```csharp
        // Step 4: Hide the entire group from view.
        groupShape.Hidden = true;
```

Lorsque `Hidden` vaut `true`, la forme n’apparaît pas dans le document rendu, mais elle reste dans le XML. Cela est utile pour stocker des métadonnées ou des espaces réservés que vous révélerez plus tard par programmation.

## Enregistrer le document contenant les formes groupées

Enfin, écrivez le document sur le disque. Le fichier contiendra le groupe masqué, que vous pouvez vérifier en ouvrant le document dans Microsoft Word et en activant « Afficher le texte masqué » (Fichier → Options → Affichage).

```csharp
        // Step 5: Save the document.
        doc.Save("GroupedShapes.docx");
    }
}
```

L’exécution du programme crée `GroupedShapes.docx` dans le dossier de sortie. L’ouverture du fichier ne montre aucune forme visible parce que le groupe est masqué, mais le XML fait toujours référence au rectangle et à l’ellipse.

![Exemple de formes personnalisées Word](https://example.com/images/custom-shapes-word.png "Exemple de formes personnalisées Word")

*La capture d’écran illustre le groupe masqué (visible uniquement lorsque le texte masqué est activé).*

## Variations courantes et cas limites

### Ajouter plus de deux formes

Vous pouvez ajouter n’importe quel nombre de formes à un `GroupShape`. Appelez simplement `groupShape.AppendChild` pour chaque nouvelle forme. Gardez à l’esprit que chaque enfant doit être créé avec la même instance de `DocumentBuilder` ; sinon, vous recevrez une `ArgumentException`.

### Modifier la visibilité après l’enregistrement

Si vous devez révéler une forme masquée ultérieurement, chargez le document, localisez le groupe et définissez `Hidden = false`.

```csharp
Document loaded = new Document("GroupedShapes.docx");
GroupShape loadedGroup = (GroupShape)loaded.GetChildNodes(NodeType.GroupShape, true)[0];
loadedGroup.Hidden = false;
loaded.Save("VisibleGroupedShapes.docx");
```

### Positionner les formes par rapport au texte

Par défaut, les formes insérées sont ancrées au paragraphe où le builder est positionné. Pour les ancrer à une page ou à une marge spécifique, ajustez les propriétés `RelativeHorizontalPosition` et `RelativeVerticalPosition`.

```csharp
rectangleShape.RelativeHorizontalPosition = RelativeHorizontalPosition.Page;
rectangleShape.RelativeVerticalPosition = RelativeVerticalPosition.Page;
```

### Compatibilité avec les versions plus anciennes de Word

Aspose.Words écrit le format Open XML moderne, lisible par Word 2007 et versions ultérieures. Si vous devez prendre en charge Word 2003, enregistrez le document au format `.doc` au lieu de `.docx`. Les API de formes restent les mêmes.

## Conseils pratiques

* **Astuce :** Définissez `Shape.WrapType = WrapType.None` lorsque vous voulez que la forme flotte au-dessus du texte sans affecter la mise en page.  
* **Attention :** Ajouter une forme à un groupe qui contient déjà la même instance de forme déclenchera une `InvalidOperationException`. Créez toujours une nouvelle forme avant de l’ajouter.  
* **Note de performance :** Regrouper de nombreuses formes peut augmenter la taille du fichier car la géométrie de chaque forme est stockée séparément. Si vous avez seulement besoin d’un composite visuel, envisagez de dessiner une forme unique avec un chemin complexe plutôt que d’utiliser un groupe.

## Listing complet du code source

Voici le programme complet, prêt à être exécuté. Copiez‑le dans un nouveau projet console, restaurez le package NuGet, puis lancez‑le.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace CustomShapesWordDemo
{
    class Program
    {
        static void Main()
        {
            // Create a new document and a DocumentBuilder.
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // Insert a rectangle shape (100 pt × 50 pt).
            Shape rectangleShape = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            rectangleShape.FillColor = System.Drawing.Color.LightBlue;
            rectangleShape.StrokeColor = System.Drawing.Color.DarkBlue;

            // Insert an ellipse shape (80 pt × 80 pt).
            Shape ellipseShape = builder.InsertShape(ShapeType.Ellipse, 80, 80);
            ellipseShape.FillColor = System.Drawing.Color.LightCoral;
            ellipseShape.StrokeColor = System.Drawing.Color.Maroon;

            // Create a group shape and add both shapes to it.
            GroupShape groupShape = builder.InsertGroupShape();
            groupShape.AppendChild(rectangleShape);
            groupShape.AppendChild(ellipseShape);
            groupShape.Left = 100;
            groupShape.Top = 150;

            // Hide the entire group.
            groupShape.Hidden = true;

            // Save the document.
            doc.Save("GroupedShapes.docx");

            Console.WriteLine("Document created successfully.");
        }
    }
}
```

L’exécution du programme produit `GroupedShapes.docx`. L’ouverture du fichier dans Word ne montre aucune forme visible tant que le texte masqué n’est pas affiché, confirmant que **le masquage d’une forme Word** a fonctionné comme prévu.

## Conclusion

Vous savez maintenant comment utiliser **des formes personnalisées Word** en C# pour insérer une forme rectangulaire, **regrouper plusieurs formes**, et **masquer une forme Word** lorsque cela est nécessaire. L’exemple complet démontre un flux de travail pratique que vous pouvez adapter à des scénarios de génération de documents plus complexes, tels que des diagrammes dynamiques, des espaces réservés pour des données ultérieures ou des modèles interactifs.

**Prochaines étapes**

* Explorez d’autres types de formes comme `ShapeType.Polygon` ou `ShapeType.Line`.  
* Combinez des formes groupées avec des contrôles de contenu pour créer des modèles réutilisables.  
* Apprenez à exporter le document en PDF tout en conservant les propriétés des formes.

N’hésitez pas à expérimenter avec le code, à ajuster les dimensions ou à ajouter du texte à l’intérieur des formes. Maîtriser les formes personnalisées Word ouvre la porte à une automatisation Word sophistiquée qui dépasse le texte brut. Bon codage !


## Que devez‑vous apprendre ensuite ?


Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut du code complet fonctionnel avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [How to insert shape and group multiple shapes using Aspose.Words DocumentBuilder in C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Create rectangle shape and group multiple shapes in C#](/words/english/net/programming-with-shapes/create-rectangle-shape-and-group-multiple-shapes-in-c/)
- [How to group shapes in Word using C# and Aspose.Words](/words/english/net/programming-with-shapes/how-to-group-shapes-in-word-using-c-and-aspose-words/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}