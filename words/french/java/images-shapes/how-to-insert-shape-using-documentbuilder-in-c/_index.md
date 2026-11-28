---
category: general
date: 2026-11-28
description: Insérer une forme à l’aide de DocumentBuilder en C# pour créer des formes
  groupées dans un fichier DOCX. Suivez ce guide pas à pas d’Aspose.Words avec le
  code complet.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert shape using DocumentBuilder
- group shape
- rectangle shape
- Aspose.Words DocumentBuilder
- C# shape insertion
language: fr
lastmod: 2026-11-28
og_description: Insérer une forme avec DocumentBuilder en C# pour créer des formes
  rectangulaires groupées dans un fichier DOCX. Découvrez le code complet, pourquoi
  chaque étape est importante et comment l'étendre.
og_image_alt: Diagram showing insert shape using DocumentBuilder with a grouped rectangle
  shape in a Word document
og_title: Insérer une forme avec DocumentBuilder en C# – guide complet
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  headline: How to insert shape using DocumentBuilder in C#
  type: TechArticle
- description: Insert shape using DocumentBuilder in C# to create grouped shapes in
    a DOCX file. Follow this step‑by‑step Aspose.Words guide with full code.
  name: How to insert shape using DocumentBuilder in C#
  steps:
  - name: Expected output
    text: 'Running the program creates `GroupShape.docx`. Opening the file shows:'
  - name: Adding more shapes
    text: 'You can append additional shapes (e.g., `ShapeType.Ellipse`) to the same
      `GroupShape`:'
  - name: Changing group positioning
    text: 'After adding all child shapes, you might want to move the entire group:'
  - name: Using other shape types
    text: Aspose.Words supports many `ShapeType` values, such as `ShapeType.Line`,
      `ShapeType.Arrow`, `ShapeType.Picture`. Replace `ShapeType.Rectangle` with any
      other enum member to get different visuals.
  type: HowTo
tags:
- Aspose.Words
- C#
- DocumentBuilder
- Shapes
title: Comment insérer une forme à l'aide de DocumentBuilder en C#
url: /fr/java/images-shapes/how-to-insert-shape-using-documentbuilder-in-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment insérer une forme à l'aide de DocumentBuilder en C#

Si vous devez **insert shape using DocumentBuilder** dans un fichier .docx, ce tutoriel vous montre exactement comment le faire avec Aspose.Words pour .NET. Que vous génériez des contrats, des rapports ou des diagrammes personnalisés, vous apprendrez à créer une group shape, ajouter un rectangle, et enregistrer le résultat — le tout en quelques lignes concises de C#.

Travailler avec les formes devient simple une fois que vous comprenez la relation entre **DocumentBuilder**, **GroupShape**, et les objets **Rectangle shape** individuels. À la fin de ce guide, vous disposerez d'un extrait de code réutilisable, comprendrez pourquoi chaque appel est nécessaire et serez prêt à adapter le modèle à d'autres types de formes.

## Prérequis

* .NET 6.0 (ou version ultérieure) installé.
* Une licence valide d'Aspose.Words pour .NET ou une licence d'évaluation temporaire.
* Une connaissance de base de C# et de Visual Studio (ou tout IDE de votre choix).

Aucun package NuGet supplémentaire n'est requis au-delà de `Aspose.Words`.

## Ce que couvre le tutoriel

* Création d'un `Document` vierge et d'un `DocumentBuilder`.
* Insertion d'une **group shape** qui agit comme conteneur.
* Ajout d'une **rectangle shape** au conteneur.
* Enregistrement du document sur le disque.
* Extension du modèle à d'autres types de formes.

Vous verrez le programme complet et exécutable ainsi qu'une brève discussion sur le but de chaque étape.

## Étape 1 : Configurer le projet et importer les espaces de noms

Créez un nouveau projet console et ajoutez la référence Aspose.Words :

```bash
dotnet new console -n ShapeDemo
cd ShapeDemo
dotnet add package Aspose.Words
```

Dans `Program.cs`, importez les espaces de noms requis :

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
```

Ces espaces de noms vous donnent accès à `Document`, `DocumentBuilder` et aux classes liées aux formes nécessaires pour **C# shape insertion**.

## Étape 2 : Initialiser le document et le DocumentBuilder

La première chose à faire lorsque vous voulez **insert shape using DocumentBuilder** est de créer un `Document` vierge et d’y attacher un `DocumentBuilder`. Le builder fournit des méthodes fluides pour ajouter du contenu, y compris des formes.

```csharp
// Step 2: Create a new blank document and a DocumentBuilder
Document doc = new Document();
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Pourquoi c'est important* : `Document` représente l'intégralité du fichier Word en mémoire. `DocumentBuilder` est l'API principale pour remplir ce document. Sans un builder, vous ne pouvez pas appeler `InsertShape` ou `InsertGroupShape`.

## Étape 3 : Insérer une group shape pour servir de conteneur

Une **group shape** regroupe plusieurs objets de dessin afin qu'ils se déplacent et se redimensionnent ensemble. Cela est utile pour les diagrammes composites ou lorsque vous souhaitez traiter plusieurs formes comme une seule unité.

```csharp
// Step 3: Insert a group shape that will act as a container
GroupShape groupShape = builder.InsertGroupShape();
```

`InsertGroupShape` renvoie un objet `GroupShape` positionné à l'emplacement actuel du curseur. Vous pouvez ensuite ajuster sa taille, sa position ou sa rotation.

## Étape 4 : Insérer une rectangle shape et l'ajouter au groupe

Nous ajoutons maintenant une **rectangle shape** — l'un des types de formes les plus courants. Vous pouvez remplacer `ShapeType.RECTANGLE` par tout autre `ShapeType` (par ex., `ELLIPSE`, `POLYLINE`) pour créer différents graphiques.

```csharp
// Step 4: Insert a rectangle shape and add it to the group
Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
groupShape.AppendChild(rectangle);
```

*Pourquoi nous utilisons `AppendChild`* : Le rectangle est créé dans le story principal du document, mais nous voulons qu'il appartienne au groupe. `AppendChild` déplace le rectangle dans la collection interne du groupe, garantissant qu'il hérite des transformations du groupe.

Vous pouvez également définir la couleur de remplissage, le style de ligne ou le texte à l'intérieur du rectangle :

```csharp
rectangle.FillColor = System.Drawing.Color.LightBlue;
rectangle.Line.Color = System.Drawing.Color.DarkBlue;
rectangle.TextPath.Text = "Demo";
rectangle.TextPath.FontFamily = "Arial";
```

Ces paramètres optionnels illustrent comment personnaliser l'apparence de la forme.

## Étape 5 : Enregistrer le document

Enfin, persistez le document sur le disque. La méthode `Save` écrit automatiquement le fichier DOCX, y compris toutes les formes groupées.

```csharp
// Step 5: Save the document with the grouped shapes
doc.Save("GroupShape.docx");
Console.WriteLine("Document saved as GroupShape.docx");
```

Lorsque vous ouvrez le fichier généré dans Microsoft Word, vous verrez un seul objet groupé contenant un rectangle bleu clair intitulé « Demo ».

## Exemple complet et exécutable

Ci-dessous se trouve le programme complet que vous pouvez copier, coller et exécuter. Il comprend toutes les étapes ci‑dessus ainsi que quelques commentaires utiles.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ShapeDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // 1️⃣ Create a new blank document and a DocumentBuilder
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // 2️⃣ Insert a group shape that will serve as a container
            GroupShape groupShape = builder.InsertGroupShape();

            // 3️⃣ Insert a rectangle shape (100 pt wide, 50 pt tall)
            Shape rectangle = builder.InsertShape(ShapeType.Rectangle, 100, 50);
            // Optional styling
            rectangle.FillColor = System.Drawing.Color.LightBlue;
            rectangle.Line.Color = System.Drawing.Color.DarkBlue;
            rectangle.TextPath.Text = "Demo";
            rectangle.TextPath.FontFamily = "Arial";

            // 4️⃣ Add the rectangle to the group so it moves with the container
            groupShape.AppendChild(rectangle);

            // 5️⃣ Save the document to the output folder
            string outputPath = "GroupShape.docx";
            doc.Save(outputPath);
            Console.WriteLine($"Document saved as {outputPath}");
        }
    }
}
```

### Résultat attendu

L'exécution du programme crée `GroupShape.docx`. L'ouverture du fichier montre :

* Une seule **group shape** contenant une **rectangle shape**.
* Le rectangle mesure 100 pt × 50 pt, rempli de bleu clair, avec une bordure bleu foncé et le texte « Demo ».
* Le groupe peut être sélectionné dans son ensemble et redimensionné ou pivoté, affectant le rectangle de manière uniforme.

## Étendre le modèle

### Ajouter d'autres formes

Vous pouvez ajouter des formes supplémentaires (par ex., `ShapeType.Ellipse`) au même `GroupShape` :

```csharp
Shape ellipse = builder.InsertShape(ShapeType.Ellipse, 80, 80);
groupShape.AppendChild(ellipse);
```

### Modifier le positionnement du groupe

Après avoir ajouté toutes les formes enfants, vous pouvez vouloir déplacer le groupe entier :

```csharp
groupShape.Left = 150;   // points from the left margin
groupShape.Top = 200;    // points from the top margin
```

### Utiliser d'autres types de formes

Aspose.Words prend en charge de nombreuses valeurs `ShapeType`, telles que `ShapeType.Line`, `ShapeType.Arrow`, `ShapeType.Picture`. Remplacez `ShapeType.Rectangle` par tout autre membre d'énumération pour obtenir des visuels différents.

## Pièges courants et astuces professionnelles

| Problème | Pourquoi cela se produit | Solution |
|----------|--------------------------|----------|
| Les formes apparaissent sur la mauvaise page | Le curseur du builder a été déplacé avant l'insertion du groupe | Appelez `builder.MoveToDocumentEnd()` ou définissez `builder.CurrentParagraph` avant `InsertGroupShape`. |
| Le groupe ne contient pas la forme | Vous avez appelé `InsertShape` après le groupe mais avez oublié `AppendChild` | Utilisez toujours `groupShape.AppendChild(shape)` pour attacher la forme au groupe. |
| Le fichier enregistré est corrompu | L'absence de licence entraîne des filigranes d'évaluation qui tronquent le fichier | Appliquez une licence valide (`License license = new License(); license.SetLicense("Aspose.Words.lic");`). |

## Conclusion

Vous savez maintenant comment **insert shape using DocumentBuilder** pour créer des graphiques groupés dans un document Word avec C#. La solution complète crée une `GroupShape`, ajoute une `Rectangle shape`, personnalise son apparence et enregistre le fichier. À partir de là, vous pouvez expérimenter d'autres types de formes, plusieurs groupes ou un positionnement dynamique pour répondre à vos besoins de génération de documents.

---

*Prochaines étapes* : Explorez les transformations de **group shape** (rotation, mise à l'échelle), intégrez des **pictures** dans les groupes, ou générez des diagrammes de type organigramme en combinant plusieurs formes. Tous ces éléments reposent sur les mêmes fondamentaux du **Aspose.Words DocumentBuilder** présentés ici.

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment insérer une forme et regrouper plusieurs formes à l'aide d'Aspose.Words DocumentBuilder en C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Créer une Group Shape dans un document Word à l'aide d'Aspose.Words pour .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Insérer du contenu à l'aide de DocumentBuilder dans Aspose.Words pour .NET](/words/english/net/add-content-using-document-builder/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}