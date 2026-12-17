---
category: general
date: 2026-12-01
description: Apprenez à regrouper des formes dans Word avec Aspose.Words C#. Ce guide
  étape par étape couvre la création de formes, le regroupement et l’enregistrement
  du document.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to group shapes in Word
- Aspose.Words shape grouping
- C# Word shape API
- InsertGroupShape method
- grouped shapes in Word
language: fr
lastmod: 2026-12-01
og_description: Comment regrouper des formes dans Word en utilisant Aspose.Words C#.
  Suivez ce tutoriel pour créer des rectangles, des cercles et les regrouper programmétiquement.
og_image_alt: Screenshot showing grouped rectangle and circle shapes inside a Word
  document
og_title: Comment regrouper des formes dans Word avec Aspose.Words – guide complet
  C#
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  headline: How to group shapes in Word using Aspose.Words C#
  type: TechArticle
- description: Learn how to group shapes in Word with Aspose.Words C#. This step‑by‑step
    guide covers shape creation, grouping, and saving the document.
  name: How to group shapes in Word using Aspose.Words C#
  steps:
  - name: 3.1 Rectangle shape
    text: '```csharp // Create a rectangle with explicit size Shape rectangle = new
      Shape(doc, ShapeType.Rectangle) { Width = 200, // points; 1 point = 1/72 inch
      Height = 100, // Optional: give it a visible border and fill color StrokeColor
      = System.Drawing.Color.Black, FillColor = System.Drawing.Color.LightGr'
  - name: 3.2 Circle (ellipse) shape
    text: '```csharp // Create an ellipse that will look like a perfect circle because
      width == height Shape circle = new Shape(doc, ShapeType.Ellipse) { Width = 100,
      Height = 100, Left = 50, // Horizontal offset relative to the rectangle StrokeColor
      = System.Drawing.Color.DarkBlue, FillColor = System.Drawing.'
  - name: What the group does
    text: '* All child shapes move together when you drag the group in Word. * Resizing
      the group proportionally scales each child. * You can still access individual
      members via `group.GetChildNodes(NodeType.Shape, true)` if you need fine‑grained
      control later.'
  - name: Expected output
    text: 'Running the program prints a confirmation line such as:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
title: Comment regrouper des formes dans Word en utilisant Aspose.Words C#
url: /fr/net/programming-with-shapes/how-to-group-shapes-in-word-using-aspose-words-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment regrouper des formes dans Word avec Aspose.Words C#

Si vous avez besoin de **comment regrouper des formes dans Word** pour un rapport, un flyer ou un document automatisé, ce guide vous fournit une solution prête à l’emploi. En utilisant l’API Aspose.Words C# vous pouvez créer n’importe quelle combinaison de rectangles, d’ellipses ou de dessins personnalisés, puis les regrouper en une seule forme groupée qui se comporte comme une unité.

Le regroupement des formes simplifie le positionnement, le redimensionnement et l’application d’un formatage collectif—exactement ce à quoi vous vous attendez lorsque vous sélectionnez manuellement plusieurs objets dans l’interface Word. Dans les sections suivantes, nous parcourrons chaque étape, expliquerons pourquoi chaque appel est important et montrerons le code complet et exécutable.

Vous verrez également comment la fonctionnalité **Aspose.Words shape grouping** s’intègre avec l’**API C# Word shape**, comment utiliser la **méthode InsertGroupShape**, et quels points considérer pour les cas limites tels que les groupes imbriqués ou les différents formats de document.

## Prérequis

* .NET 6.0 (ou version ultérieure) installé – Aspose.Words prend en charge .NET Standard 2.0+.
* Une licence Aspose.Words valide (ou une clé d’évaluation gratuite) pour éviter les filigranes.
* Visual Studio 2022 (ou tout IDE C#) pour compiler et exécuter l’exemple.
* Une connaissance de base de la syntaxe C# et du modèle d’objet Word.

Aucun package NuGet supplémentaire n’est requis au‑delà de `Aspose.Words`.

## Étape 1 : Configurer le projet et importer les espaces de noms

Créez un nouveau projet console et ajoutez le package Aspose.Words :

```bash
dotnet new console -n GroupShapesDemo
cd GroupShapesDemo
dotnet add package Aspose.Words
```

Ensuite, ouvrez `Program.cs` et ajoutez les directives `using` requises :

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
```

Ces espaces de noms exposent l’**API C# Word shape** qui vous permet de créer, positionner et regrouper des formes.

## Étape 2 : Créer un document vierge et un DocumentBuilder

Un `Document` représente le fichier Word, tandis qu’un `DocumentBuilder` fournit une interface fluide pour insérer du contenu.

```csharp
// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder works on the document's current node (initially the body)
DocumentBuilder builder = new DocumentBuilder(doc);
```

*Pourquoi c’est important* : le builder suit le point d’insertion, de sorte que toute forme que vous ajoutez apparaîtra à l’endroit où le curseur se trouve actuellement.

## Étape 3 : Définir les formes individuelles

### 3.1 Forme rectangle

```csharp
// Create a rectangle with explicit size
Shape rectangle = new Shape(doc, ShapeType.Rectangle)
{
    Width = 200,   // points; 1 point = 1/72 inch
    Height = 100,
    // Optional: give it a visible border and fill color
    StrokeColor = System.Drawing.Color.Black,
    FillColor = System.Drawing.Color.LightGray
};
```

### 3.2 Forme cercle (ellipse)

```csharp
// Create an ellipse that will look like a perfect circle because width == height
Shape circle = new Shape(doc, ShapeType.Ellipse)
{
    Width = 100,
    Height = 100,
    Left = 50,                 // Horizontal offset relative to the rectangle
    StrokeColor = System.Drawing.Color.DarkBlue,
    FillColor = System.Drawing.Color.LightBlue
};
```

*Pourquoi c’est important* : définir `Left` positionne le cercle par rapport à l’origine du rectangle, ce qui détermine la façon dont les deux formes se chevauchent une fois regroupées.

## Étape 4 : Regrouper les formes ensemble

Aspose.Words fournit la méthode `InsertGroupShape`, qui accepte un tableau d’objets `Shape` et renvoie une nouvelle `Shape` parent contenant ces objets.

```csharp
// Insert the two shapes as a single group
Shape group = builder.InsertGroupShape(new[] { rectangle, circle });

// Give the group a meaningful title – useful for accessibility tools
group.Title = "MyGroup";

// You can also set a border or background for the whole group if desired
group.StrokeColor = System.Drawing.Color.DarkRed;
group.FillColor = System.Drawing.Color.Transparent;
```

### Ce que fait le groupe

* Toutes les formes enfants se déplacent ensemble lorsque vous faites glisser le groupe dans Word.  
* Redimensionner le groupe le fait proportionnellement à chaque enfant.  
* Vous pouvez toujours accéder aux membres individuels via `group.GetChildNodes(NodeType.Shape, true)` si vous avez besoin d’un contrôle fin ultérieurement.

## Étape 5 : Enregistrer le document

Enfin, écrivez le document sur le disque. Vous pouvez choisir n’importe quel format pris en charge (`.docx`, `.pdf`, `.html`, etc.). Ici nous enregistrons sous forme de document Word :

```csharp
// Replace YOUR_DIRECTORY with an absolute or relative path
string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
doc.Save(outputPath);

Console.WriteLine($"Document saved to {outputPath}");
```

Lorsque vous ouvrez `GroupShapeExample.docx` dans Microsoft Word, vous verrez un rectangle avec un cercle le chevauchant partiellement, les deux enfermés dans un seul groupe.

## Exemple complet, exécutable

Voici le programme complet que vous pouvez copier, coller et exécuter sans modification (à l’exception de la licence si vous en avez une).

```csharp
using System;
using System.IO;
using Aspose.Words;
using Aspose.Words.Drawing;

class Program
{
    static void Main()
    {
        // 1️⃣ Initialize document and builder
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2️⃣ Create rectangle
        Shape rectangle = new Shape(doc, ShapeType.Rectangle)
        {
            Width = 200,
            Height = 100,
            StrokeColor = System.Drawing.Color.Black,
            FillColor = System.Drawing.Color.LightGray
        };

        // 3️⃣ Create circle (ellipse)
        Shape circle = new Shape(doc, ShapeType.Ellipse)
        {
            Width = 100,
            Height = 100,
            Left = 50,
            StrokeColor = System.Drawing.Color.DarkBlue,
            FillColor = System.Drawing.Color.LightBlue
        };

        // 4️⃣ Group them together
        Shape group = builder.InsertGroupShape(new[] { rectangle, circle });
        group.Title = "MyGroup";
        group.StrokeColor = System.Drawing.Color.DarkRed; // optional styling

        // 5️⃣ Save the file
        string outputPath = Path.Combine(Environment.CurrentDirectory, "GroupShapeExample.docx");
        doc.Save(outputPath);
        Console.WriteLine($"Document saved to {outputPath}");
    }
}
```

### Sortie attendue

L’exécution du programme affiche une ligne de confirmation telle que :

```
Document saved to C:\Path\To\Your\Project\GroupShapeExample.docx
```

L’ouverture du `.docx` généré montre les formes regroupées exactement comme décrit.

## Questions fréquentes et gestion des cas limites

| Question | Réponse |
|----------|--------|
| **Puis‑je regrouper plus de deux formes ?** | Oui. Passez n’importe quel nombre d’objets `Shape` à `InsertGroupShape`. |
| **Que faire si j’ai besoin de groupes imbriqués ?** | Créez un groupe, puis traitez ce groupe comme une forme et passez‑le à un autre appel `InsertGroupShape`. |
| **Le groupe fonctionnera‑t‑il dans les versions plus anciennes de Word (par ex., Word 2003) ?** | Aspose.Words enregistre le groupe en utilisant le schéma Office Open XML, qui est pris en charge par Word 2007+. Pour les fichiers `.doc` hérité, vous devez d’abord convertir le document au format plus récent. |
| **Comment dégrouper programmatique ?** | Parcourez `group.GetChildNodes(NodeType.Shape, true)` et insérez chaque enfant de nouveau dans le document, puis supprimez la forme groupe. |
| **Y a‑t‑il un impact sur les performances avec de nombreux groupes ?** | Le regroupement lui‑même est peu coûteux ; les problèmes de performances n’apparaissent que lorsque vous manipulez des milliers de formes, auquel cas il faut envisager de simplifier la mise en page. |

## Astuces pro pour un regroupement de formes robuste

* **Définissez `WrapType`** sur chaque forme enfant si vous avez besoin d’un comportement d’habillage de texte spécifique après le regroupement.  
* **Utilisez `RelativeHorizontalPosition`** et `RelativeVerticalPosition` pour rendre le groupe réactif aux marges de page ou aux colonnes.  
* **Appliquez un remplissage transparent** (`FillColor = System.Drawing.Color.Transparent`) au groupe si vous ne voulez aucune couleur d’arrière‑plan qui interfère avec le contenu sous‑jacent.  
* **Licencez tôt** : appelez `Aspose.Words.License license = new Aspose.Words.License(); license.SetLicense("Aspose.Words.lic");` avant de créer tout document afin d’éviter les filigranes d’évaluation.

## Conclusion

Dans ce tutoriel, vous avez appris **comment regrouper des formes dans Word** en utilisant la bibliothèque Aspose.Words C#. Nous avons couvert la création de formes individuelles, leur positionnement, l’utilisation de la **méthode InsertGroupShape**, et l’enregistrement du résultat. Avec le code fourni, vous pouvez désormais automatiser la création de diagrammes complexes, générer des modèles de marque ou construire des rapports dynamiques qui maintiennent les graphiques associés ensemble.

Ensuite, explorez des sujets connexes tels que **l’ajout de texte à une forme groupée**, **l’application d’effets d’animation**, ou **l’exportation du document groupé vers PDF**—tout cela est réalisable avec la même **API Aspose.Words shape grouping**.

Bon codage, et n’hésitez pas à expérimenter avec différentes formes, couleurs et hiérarchies de groupes pour répondre à vos besoins d’automatisation de documents !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d’implémentation alternatives dans vos propres projets.

- [Créer une forme groupée dans un document Word à l’aide d’Aspose.Words pour .NET](/words/english/net/working-with-shapes/add-group-shape/)
- [Comment insérer une forme et regrouper plusieurs formes en utilisant Aspose.Words DocumentBuilder en C#](/words/english/net/add-content-using-document-builder/how-to-insert-shape-and-group-multiple-shapes-using-document/)
- [Regrouper des formes dans Word avec Aspose.Words – Guide complet C#](/words/english/net/programming-with-shapes/group-shapes-in-word-with-aspose-words-complete-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}