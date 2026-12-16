---
category: general
date: 2026-11-28
description: Apprenez à ajouter des contrôles ActiveX en C# — insérer un contrôle
  ActiveX, ajouter un bouton de commande et enregistrer le document au format DOCX.
  Guide étape par étape pour des fichiers Word interactifs.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: fr
lastmod: 2026-11-28
og_description: Comment ajouter des contrôles ActiveX en C# — insérer un contrôle
  ActiveX, ajouter un bouton de commande et enregistrer le document au format DOCX.
  Suivez ce guide complet pour des fichiers Word interactifs.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Comment ajouter des contrôles ActiveX à un document Word avec C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  headline: How to add ActiveX controls to a Word document with C#
  type: TechArticle
- description: Learn how to add ActiveX controls in C#—insert ActiveX control, add
    command button, and save document as DOCX. Step‑by‑step guide for interactive
    Word files.
  name: How to add ActiveX controls to a Word document with C#
  steps:
  - name: Why use Forms2OleControl?
    text: '* **Compatibility** – ActiveX controls are fully supported by Microsoft
      Word on Windows. * **Interactivity** – Users can click the button to run a macro,
      launch a URL, or execute a COM object. * **Portability** – The control is stored
      inside the `.docx` package, so the file remains a single, self‑co'
  - name: Expected output
    text: 'Running the program prints:'
  - name: Next steps
    text: '* Explore **add interactive button** events by linking a VBA macro. * Replace
      the command button with other ActiveX types such as **insert activex control**
      → `Forms2OleControlType.CheckBox`. * Combine ActiveX controls with **Aspose.Words**
      content controls for richer user experiences. * Review the '
  type: HowTo
tags:
- Aspose.Words
- C#
- ActiveX
- Document automation
title: Comment ajouter des contrôles ActiveX à un document Word avec C#
url: /fr/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment ajouter des contrôles ActiveX à un document Word avec C#

Si vous avez besoin de **how to add activex** à un fichier Microsoft Word, ce guide vous montre les étapes exactes. Vous verrez comment insérer un contrôle ActiveX, ajouter un bouton de commande, et enfin **save document as docx** sans quitter l'IDE.

Ajouter un bouton interactif à un document Word est une exigence courante lorsque vous souhaitez que les utilisateurs déclenchent des macros ou des processus externes directement depuis le fichier. Dans les sections ci‑dessous, nous couvrons tout ce dont vous avez besoin — y compris les prérequis, une liste complète de code, et des conseils pour gérer les cas limites.

## Prérequis

* .NET 6.0 ou ultérieur (l'exemple fonctionne avec .NET Core et .NET Framework)
* Une licence pour **Aspose.Words for .NET** (l'essai gratuit fonctionne pour l'évaluation)
* Visual Studio 2022 ou tout éditeur compatible C#
* Familiarité de base avec C# et le modèle d'objet Word

> **Astuce :** Installez le package NuGet Aspose.Words avec `dotnet add package Aspose.Words` pour éviter la gestion manuelle des DLL.

## Étape 1 : Configurer le projet et importer les espaces de noms

Créez une nouvelle application console et ajoutez les directives `using` requises. Cette étape prépare l'environnement pour travailler avec des documents Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

L'espace de noms `Aspose.Words` fournit les classes `Document`, `DocumentBuilder` et `Forms2OleControl` que nous utiliserons pour **insert activex control**.

## Étape 2 : Créer un document Word vide

La première ligne exécutable du tutoriel crée un nouvel objet document vide. Cet objet représente l'intégralité du fichier `.docx` en mémoire.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Créer un `Document` vierge garantit qu'aucun formatage caché n'interfère avec le contrôle ActiveX que nous ajouterons plus tard.

## Étape 3 : Initialiser un DocumentBuilder

`DocumentBuilder` est l'API fluide d'Aspose.Words pour insérer du contenu. L'initialiser lie le builder au document que nous venons de créer.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Disposer d'un builder nous permet de positionner le curseur, d'ajouter des paragraphes, et surtout d'**add interactive button** éléments.

## Étape 4 : Insérer un bouton de commande ActiveX

Nous allons maintenant réellement **add command button** — le contrôle ActiveX qui apparaît comme un bouton cliquable dans Word. La méthode `InsertForms2OleControl` renvoie un objet `Forms2OleControl` que nous pouvons configurer.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

La valeur d'énumération `Forms2OleControlType.CommandButton` indique à Aspose.Words de créer un bouton de commande Windows standard. Si vous avez besoin d'un contrôle différent (par ex., une case à cocher), remplacez l'énumération en conséquence.

### Pourquoi utiliser Forms2OleControl ?

* **Compatibilité** – Les contrôles ActiveX sont entièrement pris en charge par Microsoft Word sous Windows.
* **Interactivité** – Les utilisateurs peuvent cliquer sur le bouton pour exécuter une macro, lancer une URL ou exécuter un objet COM.
* **Portabilité** – Le contrôle est stocké à l'intérieur du package `.docx`, de sorte que le fichier reste un document unique et autonome.

## Étape 5 : Configurer la légende du bouton

Un bouton sans texte est déroutant. La méthode `SetCaption` définit l'étiquette que l'utilisateur final voit.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Vous pouvez également ajuster d'autres propriétés comme la taille, la police ou le nom de macro. Pour une démonstration rapide, la légende « Click Me » suffit.

## Étape 6 : Enregistrer le document au format DOCX

Enfin, nous **save document as docx**. La méthode `Save` écrit la représentation en mémoire sur le disque, en incorporant le contrôle ActiveX dans le fichier.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Le fichier `ActiveXExample.docx` contient désormais un bouton interactif qui fonctionne dans Microsoft Word (Windows uniquement). L'ouverture du fichier dans Word affichera un **add interactive button** cliquable.

> **Remarque :** Si vous ouvrez le fichier généré sous macOS ou dans Office Online, le contrôle ActiveX apparaîtra désactivé car ces plateformes ne prennent pas en charge ActiveX.

## Exemple complet et exécutable

En assemblant toutes les pièces, voici un programme complet que vous pouvez copier, coller et exécuter :

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;

namespace ActiveXDemo
{
    class Program
    {
        static void Main()
        {
            // 1. Create a new empty document
            Document document = new Document();

            // 2. Initialise a DocumentBuilder for the document
            DocumentBuilder builder = new DocumentBuilder(document);

            // 3. Insert a CommandButton ActiveX control
            Forms2OleControl commandButton = builder.InsertForms2OleControl(
                Forms2OleControlType.CommandButton);

            // 4. Set the button caption
            commandButton.SetCaption("Click Me");

            // 5. Save the document as DOCX
            document.Save("ActiveXExample.docx", SaveFormat.Docx);

            Console.WriteLine("Document created successfully: ActiveXExample.docx");
        }
    }
}
```

### Résultat attendu

L'exécution du programme affiche :

```
Document created successfully: ActiveXExample.docx
```

Lorsque vous ouvrez `ActiveXExample.docx` dans Microsoft Word (Windows), vous verrez un bouton intitulé **Click Me**. Cliquer dessus ne fait rien par défaut car aucune macro n'est attachée, mais le contrôle est pleinement fonctionnel et peut être relié à une macro VBA ultérieurement.

## Variations courantes et cas limites

| Scénario | Comment le gérer |
|----------|------------------|
| **Ajouter une macro au bouton** | Après avoir inséré le contrôle, utilisez le modèle d'objet Word (`Microsoft.Office.Interop.Word`) pour attribuer un nom de macro via `commandButton.MacroName = "MyMacro"` (nécessite l'interop COM). |
| **Modifier la taille du bouton** | Appelez `commandButton.SetSize(width, height)` où la largeur et la hauteur sont mesurées en points. |
| **Insérer d'autres types d'ActiveX** | Remplacez `Forms2OleControlType.CommandButton` par `Forms2OleControlType.CheckBox`, `ComboBox`, etc. |
| **Cibler les plateformes non‑Windows** | ActiveX est uniquement Windows ; envisagez d'utiliser des contrôles de contenu (`InsertContentControl`) pour une interactivité multiplateforme. |
| **Plusieurs boutons dans un même document** | Répétez les étapes 3‑5 pour chaque bouton, en déplaçant le curseur du builder selon les besoins (`builder.Writeln();`). |

## Astuces pro pour une implémentation robuste

* **Dispose objects** – Enveloppez `Document` et `DocumentBuilder` dans des instructions `using` si vous travaillez dans une application plus grande afin de libérer rapidement les ressources non gérées.
* **Version compatibility** – Aspose.Words 24.10+ prend pleinement en charge l'insertion d'ActiveX. Les versions antérieures peuvent nécessiter un appel d'API différent.
* **Testing** – Testez toujours le DOCX généré sur la version cible de Word, car les paramètres de sécurité peuvent bloquer les contrôles ActiveX par défaut.
* **Security** – Si vous distribuez le document à l'extérieur, signez la macro (le cas échéant) et informez les utilisateurs que le fichier contient des composants ActiveX.

## Conclusion

Vous savez maintenant **how to add activex** des contrôles à un document Word en utilisant C#. Le tutoriel a couvert la création d'un document, **insert activex control**, **add command button**, la personnalisation de la légende du bouton, et **save document as docx**. Avec le code complet et exécutable, vous pouvez commencer à créer des fichiers Word interactifs pour des outils internes, des rapports ou des formulaires de saisie de données.

### Prochaines étapes

* Explorez les événements **add interactive button** en liant une macro VBA.
* Remplacez le bouton de commande par d'autres types d'ActiveX tels que **insert activex control** → `Forms2OleControlType.CheckBox`.
* Combinez les contrôles ActiveX avec les contrôles de contenu **Aspose.Words** pour des expériences utilisateur plus riches.
* Consultez la documentation Aspose.Words sur [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) pour une personnalisation plus approfondie.

N'hésitez pas à expérimenter avec le code, à l'adapter à votre propre flux de travail, et à partager vos résultats dans les commentaires !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications étape par étape pour vous aider à maîtriser des fonctionnalités API supplémentaires et à explorer des approches d'implémentation alternatives dans vos propres projets.

- [Comment ajouter un contrôle ActiveX Word dans Word avec C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [Comment ajouter un bouton de commande programmé dans un document Word](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Créer un document Word programmé et ajouter un bouton ActiveX](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}