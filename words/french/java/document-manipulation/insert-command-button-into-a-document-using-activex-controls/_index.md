---
category: general
date: 2026-12-01
description: Insérez un bouton de commande dans un document avec ActiveX. Apprenez
  comment ajouter un bouton interactif, définir le texte du bouton et ajouter un contrôle
  ActiveX en quelques étapes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: fr
lastmod: 2026-12-01
og_description: Insérer un bouton de commande à l'aide des contrôles ActiveX. Ce guide
  montre comment ajouter un bouton interactif, définir le texte du bouton et ajouter
  rapidement un contrôle ActiveX.
og_image_alt: Diagram of a document with an inserted command button
og_title: Insérer un bouton de commande avec ActiveX – guide étape par étape
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Insérer un bouton de commande dans un document à l'aide de contrôles ActiveX
url: /fr/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Insérer un bouton de commande dans un document à l'aide de contrôles ActiveX

Si vous devez **insérer un bouton de commande** dans un document, ce tutoriel montre le processus complet. Vous verrez comment ajouter un bouton interactif, définir sa légende et intégrer le contrôle ActiveX en quelques lignes de code seulement.

De nombreux développeurs se demandent **comment ajouter des objets bouton** à une mise en page de type Word sans ouvrir l'interface complète. À la fin de ce guide, vous disposerez d’un extrait réutilisable qui fonctionne avec n’importe quelle bibliothèque de construction OLE‑aware, et vous comprendrez les pièges liés à la taille, au positionnement et à la gestion de la légende.

## Prérequis

Avant de commencer, assurez‑vous d’avoir :

* Un projet .NET ciblant .NET 6 ou supérieur (le code fonctionne également sur .NET Framework 4.8).  
* Une référence à la bibliothèque de génération de documents qui expose `builder.insertForms2OleControl`.  
* Une connaissance de base du C# et des concepts OLE/ActiveX.

Aucun package NuGet supplémentaire n’est requis au‑delà de la bibliothèque du builder elle‑même.

## Insérer un bouton de commande avec le générateur de documents

La première étape consiste à appeler la méthode `insertForms2OleControl` du builder. Cette méthode crée un contrôle OLE de type **CommandButton** et renvoie une instance `Forms2OleControl` que vous pouvez configurer davantage.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Pourquoi cela fonctionne :**  
`InsertForms2OleControl` enregistre le contrôle comme objet OLE, que le document hôte traite comme n’importe quel autre élément incorporé. La méthode renvoie un wrapper fortement typé (`Forms2OleControl`) qui expose des propriétés telles que `Caption`, `Enabled` et des hooks d’événement.

## Ajouter un bouton interactif à la mise en page

Une fois le contrôle présent dans le document, vous pouvez le rendre visuellement distinct ou y associer un comportement UI supplémentaire. Le builder fournit généralement des méthodes pour définir les propriétés directement sur l’objet retourné.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Astuce :** Lorsque vous prévoyez de distribuer le document à des utilisateurs pouvant avoir des réglages DPI d’écran différents, privilégiez les unités en points (comme indiqué) plutôt que les valeurs en pixels. Cela garantit que le bouton s’ajuste correctement sur tous les appareils.

## Définir le texte du bouton (légende)

L’une des exigences les plus courantes est de **définir le texte du bouton** afin que les utilisateurs sachent ce que fait le contrôle. La propriété `Caption` contrôle le libellé visible du CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Si vous devez plus tard modifier la légende en fonction de conditions d’exécution, il suffit d’assigner une nouvelle chaîne à `Caption`. La modification est persistée dans le flux OLE, de sorte que le document reflète le nouveau texte lors de la prochaine ouverture.

## Ajouter un contrôle ActiveX – considérations finales

Lorsque vous **ajoutez des contrôles activex**, gardez à l’esprit les points suivants :

| Considération                | Recommandation                                            |
|------------------------------|-----------------------------------------------------------|
| Paramètres de sécurité       | Assurez‑vous que l’application hôte fait confiance au contrôle ActiveX. |
| Compatibilité                | Testez sur la version Office la plus ancienne que vous prévoyez de supporter. |
| Gestion des événements       | La plupart des builders vous permettent de lier des événements VBA ou .NET après l’insertion. |
| Sérialisation                | Enregistrez le document après chaque modification pour éviter toute perte de données. |

Voici une version compacte qui combine toutes les étapes en une seule méthode réutilisable dans tout votre projet :

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Comment ajouter un bouton** à l’aide de l’assistant :

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

L’exécution du programme crée un document contenant un CommandButton pleinement fonctionnel, prêt à être utilisé par l’utilisateur.

## Résultat attendu

Lorsque vous ouvrez le document généré dans un hôte compatible (par ex., Microsoft Word), vous devez voir :

* Un bouton rectangulaire positionné à 200 pt du bord gauche et à 100 pt du bord supérieur.  
* La taille du bouton est de 150 pt × 50 pt.  
* L’étiquette indique **Click Me** (ou la légende que vous avez fournie).  

Cliquer sur le bouton déclenchera son action par défaut (généralement un espace réservé de macro) à moins que vous n’y attachiez du code d’événement personnalisé.

## Pièges courants et comment les éviter

| Symptom                              | Cause                              | Fix |
|--------------------------------------|------------------------------------|-----|
| Le bouton apparaît comme une boîte vide | L’application hôte bloque ActiveX   | Ajustez les paramètres de sécurité ou signez le contrôle. |
| La légende ne s’affiche pas           | Propriété incorrecte (`Text` vs `Caption`) | Utilisez `Caption` pour les contrôles CommandButton. |
| Le bouton est mal aligné              | Mélange d’unités pixel et point       | Restez sur les points ; le builder attend des points. |

## Prochaines étapes

* **Ajouter des actions de bouton interactif** en liant le contrôle à une macro VBA ou à un gestionnaire d’événement .NET.  
* Explorer d’autres contrôles ActiveX (par ex., `CheckBox`, `ComboBox`) en utilisant le même modèle `InsertForms2OleControl`.  
* Si vous devez **ajouter des boutons interactifs** sur plusieurs pages, encapsulez la logique d’insertion dans une classe utilitaire comme montré ci‑dessus.

---

### Conclusion

Vous savez maintenant comment **insérer un bouton de commande** dans un document, **ajouter des fonctionnalités de bouton interactif**, **définir le texte du bouton**, et correctement **ajouter un contrôle activex** à l’aide d’un extrait C# simple. Expérimentez avec différentes tailles, légendes et liaisons d’événements pour adapter le bouton à votre flux de travail.

Bon codage, et n’hésitez pas à partager vos variantes dans les commentaires !

## Que devriez‑vous apprendre ensuite ?


Les tutoriels suivants couvrent des sujets étroitement liés qui s’appuient sur les techniques démontrées dans ce guide. Chaque ressource inclut des exemples de code complets avec des explications pas à pas pour vous aider à maîtriser d’autres fonctionnalités de l’API et explorer des approches d’implémentation alternatives dans vos propres projets.

- [Comment insérer un bouton ActiveX dans Word – définir la légende du bouton](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Comment définir la position du bouton dans un document Word avec Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Créer un document Word vierge et ajouter un bouton ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}