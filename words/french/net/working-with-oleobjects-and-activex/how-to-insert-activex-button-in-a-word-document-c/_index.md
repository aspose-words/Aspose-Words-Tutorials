---
category: general
date: 2026-11-28
description: Apprenez à insérer un bouton de commande ActiveX dans un document Word
  à l'aide de C#. Ajoutez le bouton de commande, définissez la légende du bouton et
  créez un bouton interactif avec Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: fr
lastmod: 2026-11-28
og_description: Comment insérer un bouton de commande ActiveX dans un document Word
  en utilisant C#. Suivez le guide étape par étape pour ajouter un bouton, définir
  sa légende et créer un bouton interactif.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Comment insérer un bouton ActiveX dans un document Word (C#) – guide complet
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  headline: How to insert ActiveX button in a Word document (C#)
  type: TechArticle
- description: Learn how to insert ActiveX command button in a Word document using
    C#. Add command button, set button caption, and generate interactive button with
    Aspose.Words.
  name: How to insert ActiveX button in a Word document (C#)
  steps:
  - name: 'Create a new console project:'
    text: 'Create a new console project:'
  - name: 'Add the Aspose.Words package:'
    text: 'Add the Aspose.Words package:'
  - name: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
    text: Open the generated `Program.cs` file; you’ll write all code there for simplicity.
  - name: Open the saved file in Microsoft Word.
    text: Open the saved file in Microsoft Word.
  - name: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
    text: If the **Design Mode** is off, you’ll see a normal button that can be clicked.
  - name: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
    text: Switch to **Design Mode** (Developer → Design Mode) to edit its properties
      or assign a macro.
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Word automation
title: Comment insérer un bouton ActiveX dans un document Word (C#)
url: /fr/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment insérer un bouton ActiveX dans un document Word (C#)

Si vous devez savoir **comment insérer des contrôles ActiveX** dans un fichier Word, ce guide vous montre les étapes exactes avec Aspose.Words pour .NET. Vous allez **ajouter un bouton de commande**, **définir la légende du bouton** et **générer un bouton interactif** qui fonctionne à l'ouverture du document.

Créer un bouton interactif dans un document Word est utile pour les formulaires, les modèles, ou tout scénario où les utilisateurs finaux doivent déclencher une macro ou une action externe. Les sections suivantes vous guident à travers chaque détail, de la configuration du projet au test du fichier *.docx* final.

## Prérequis

- SDK .NET 6.0 ou version ultérieure installé  
- Visual Studio 2022 (ou tout IDE supportant C#)  
- Une licence active d’Aspose.Words pour .NET (l'essai gratuit fonctionne pour l'évaluation)  
- Familiarité de base avec C# et les concepts de documents Word  

Aucun package NuGet supplémentaire n'est requis au-delà de **Aspose.Words**.

## Étape 1 : Configurer Aspose.Words dans votre projet

1. Créez un nouveau projet console :  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Ajoutez le package Aspose.Words :  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Ouvrez le fichier `Program.cs` généré ; vous y écrirez tout le code pour plus de simplicité.

> **Astuce :** Si vous disposez d’une licence payante, appelez `License license = new License(); license.SetLicense("Aspose.Words.lic");` au début de `Main` pour éviter les filigranes d'évaluation.

## Étape 2 : Créer un nouveau document vierge

La première partie de **comment insérer ActiveX** consiste à disposer d’un objet `Document` avec lequel travailler.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;          // for RectangleF

// Initialize a new empty Word document
Document doc = new Document();

// DocumentBuilder provides a convenient API for editing the document
DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` positionne le curseur, insère du texte, des images et, surtout pour nous, des contrôles ActiveX.

## Étape 3 : Ajouter un bouton de commande (l’étape « ajouter un bouton de commande »)

Les contrôles ActiveX sont insérés via la méthode `InsertForms2OleControl`. Ici, nous plaçons un **bouton de commande** à un emplacement spécifique sur la page.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

La valeur d’énumération `OleControlType.CommandButton` indique à Aspose.Words de créer un bouton capable de déclencher des événements de clic lorsque le document est ouvert dans Word.

## Étape 4 : Définir la légende du bouton (l’étape « définir la légende du bouton »)

Un bouton sans libellé est déroutant. Utilisez la propriété `Caption` pour définir le texte que les utilisateurs voient.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Vous pouvez également ajuster d’autres propriétés visuelles comme `ForeColor`, `BackColor` ou `Font`. Ces propriétés font partie de la classe `Forms2OleControl` et se comportent comme les contrôles WinForms standard.

## Étape 5 : Enregistrer le document contenant le bouton

Maintenant que le bouton est configuré, enregistrez le document sur le disque.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Lorsque vous ouvrez `CommandButton.docx` dans Microsoft Word, vous verrez un bouton cliquable intitulé **Click Me!**. Si la sécurité des macros le permet, cliquer sur le bouton déclenchera l'Action par défaut (que vous pourrez ensuite lier à une macro VBA).

## Étape 6 : Générer le bouton interactif – tester le résultat

Pour confirmer que le bouton est réellement interactif :

1. Ouvrez le fichier enregistré dans Microsoft Word.  
2. Si le **Mode Création** est désactivé, vous verrez un bouton normal qui peut être cliqué.  
3. Passez en **Mode Création** (Développeur → Mode Création) pour modifier ses propriétés ou assigner une macro.

> **Pourquoi cela fonctionne :** Le contrôle ActiveX est stocké comme un objet OLE à l'intérieur du package *.docx*. Word interprète les données OLE et rend le contrôle à l'exécution, vous offrant un élément d'interface utilisateur vivant et interactif.

## Pièges courants lors de l'apprentissage de l'insertion d'ActiveX

| Symptôme | Cause | Solution |
|----------|-------|----------|
| Le bouton n'apparaît pas dans Word | Les coordonnées du rectangle sont en dehors des marges de la page | Utilisez `builder.PageSetup` pour récupérer les dimensions de la page et garder le rectangle à l'intérieur |
| La légende est vide | Propriété `Caption` définie après l'enregistrement du document | Toujours définir `Caption` **avant** d'appeler `doc.Save` |
| Avertissement de sécurité à l'ouverture | Paramètres de sécurité des macros/ActiveX de Word | Demandez aux utilisateurs d'activer les contrôles ActiveX pour l'emplacement du document, ou signez numériquement le document |
| Le contrôle apparaît déformé | Ratio largeur/hauteur incorrect | Ajustez les valeurs de `RectangleF` pour maintenir un ratio d'aspect correct (par ex., 120 × 30 points) |

## Code source complet – créer un bouton de document Word en un seul fichier

Voici le programme complet et exécutable qui montre **comment insérer ActiveX**, **ajouter un bouton de commande**, **définir la légende du bouton**, et **générer un bouton interactif**. Enregistrez-le sous `Program.cs` et exécutez `dotnet run`.

```csharp
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Forms;
using System.Drawing;   // Provides RectangleF

namespace WordActiveXDemo
{
    class Program
    {
        static void Main(string[] args)
        {
            // ---------------------------------------------------------
            // Step 1: Initialize the document and builder
            // ---------------------------------------------------------
            Document doc = new Document();
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // Step 2: Define where the button will be placed
            // ---------------------------------------------------------
            RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

            // ---------------------------------------------------------
            // Step 3: Insert the ActiveX CommandButton control
            // ---------------------------------------------------------
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                OleControlType.CommandButton,
                buttonRect);

            // ---------------------------------------------------------
            // Step 4: Set the button's visible properties
            // ---------------------------------------------------------
            commandButton.Caption = "Click Me!";
            commandButton.Name = "myCmdBtn";

            // ---------------------------------------------------------
            // Step 5: Save the document to disk
            // ---------------------------------------------------------
            string outputPath = @"C:\Temp\CommandButton.docx";
            doc.Save(outputPath);

            System.Console.WriteLine($"Document saved to {outputPath}");
        }
    }
}
```

**Sortie attendue :** Après l'exécution du programme, la console affiche le chemin du fichier, et l'ouverture du `CommandButton.docx` généré montre un bouton intitulé **Click Me!** positionné à 100 pt du bord gauche et du bord supérieur de la page.

## Étendre la solution – prochaines étapes

Maintenant que vous savez **comment insérer ActiveX** et que vous avez un exemple fonctionnel de **création d'un bouton de document Word**, vous pouvez explorer :

- **Attribuer une macro VBA** au bouton (`commandButton.OnClick = "MyMacro"` via l'éditeur de macros de Word)  
- **Ajouter d'autres contrôles ActiveX** comme `CheckBox`, `ComboBox` ou `TextBox` (modifier l'énumération `OleControlType`)  
- **Styliser le bouton**

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités supplémentaires de l'API et explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment ajouter un bouton ActiveX dans un document Word avec Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Créer un document Word avec un bouton ActiveX – Guide C#](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}