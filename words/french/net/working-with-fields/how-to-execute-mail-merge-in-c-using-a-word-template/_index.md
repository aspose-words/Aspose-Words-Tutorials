---
category: general
date: 2026-12-20
description: Exécutez la fusion de courrier en C# rapidement – apprenez à charger
  un modèle Word, le remplir avec des données et automatiser la fusion en quelques
  minutes.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: fr
lastmod: 2026-12-20
og_description: Execute mail merge in C# to load a Word template, fill it with data,
  and automate the merge. Follow the step‑by‑step guide for a complete, runnable solution.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Exécuter une fusion de courrier en C# – charger, remplir et automatiser
  un modèle Word
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  headline: How to execute mail merge in C# using a Word template
  type: TechArticle
- description: Execute mail merge in C# quickly – learn to load a Word template, fill
    it with data, and automate the merge in minutes.
  name: How to execute mail merge in C# using a Word template
  steps:
  - name: Prerequisites
    text: '| Requirement | Reason | |-------------|--------| | .NET 6.0 or later |
      Provides modern language features and long‑term support. | | Aspose.Words for
      .NET (NuGet `Aspose.Words`) | Supplies the `Document` class and mail‑merge functionality.
      | | A Word template (`template.docx`) containing merge field'
  - name: – Load the Word template
    text: '```csharp using Aspose.Words; using System.IO;'
  - name: – Create and populate a `DataTable`
    text: '```csharp using System.Data;'
  - name: – Execute the mail‑merge
    text: '```csharp // Step 3: Perform the mail merge using the prepared DataTable
      doc.MailMerge.Execute(dataTable); ```'
  - name: – Save the merged result
    text: '```csharp // Step 4: Save the merged document to a new file string outputPath
      = Path.Combine(AppContext.BaseDirectory, "merged.docx"); doc.Save(outputPath);
      ```'
  - name: – Verify the operation
    text: '```csharp Console.WriteLine($"Merged document saved to: {outputPath}");
      ```'
  type: HowTo
tags:
- C#
- Aspose.Words
- Document Automation
title: Comment exécuter une fusion de courrier en C# à l'aide d'un modèle Word
url: /fr/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment exécuter la fusion et publipostage en C# à l'aide d'un modèle Word

Si vous devez **exécuter une fusion et publipostage** dans une application .NET, ce guide vous montre comment **charger un modèle Word**, le remplir avec un `DataTable`, et **automatiser la fusion Word** en quelques lignes de code. Que vous génériez des lettres personnalisées, des factures ou des certificats, le modèle démontré ici fonctionne pour tout **document Word de fusion et publipostage**.

Vous terminerez le tutoriel avec un programme complet, prêt à être exécuté, qui crée un fichier `.docx` fusionné à partir d'un modèle. Les seules prérequis sont un SDK .NET récent et la bibliothèque Aspose.Words pour .NET.

## Ce que vous allez apprendre

* Comment **charger des modèles Word** en toute sécurité.  
* Comment **remplir les champs du modèle Word** à l'aide d'un `DataTable`.  
* Comment **exécuter la fusion et publipostage** avec l'API intégrée `Document.MailMerge`.  
* Comment **automatiser la fusion Word** pour le traitement par lots ou les tâches planifiées.  
* Conseils pour gérer les cas limites tels que les champs manquants ou les grands ensembles de données.

### Prérequis

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 ou ultérieur | Fournit des fonctionnalités modernes du langage et un support à long terme. |
| Aspose.Words pour .NET (NuGet `Aspose.Words`) | Fournit la classe `Document` et la fonctionnalité de fusion et publipostage. |
| Un modèle Word (`template.docx`) contenant des champs de fusion comme `«FirstName»` et `«LastName»` | La source du **document Word de fusion et publipostage**. |
| Connaissances de base en C# | Nécessaires pour comprendre le flux du code. |

> **Astuce :** Conservez votre modèle dans un dossier faisant partie du projet et définissez sa propriété *Copy to Output Directory* sur *Copy always* ; cela garantit que le chemin fonctionne à la fois dans Visual Studio et après la publication.

## Exécuter la fusion et publipostage avec Aspose.Words

Le cœur de la solution est un flux en cinq étapes qui reflète l'extrait de code ci‑dessous. Chaque étape est expliquée, suivie d'un programme complet et exécutable.

### Étape 1 – Charger le modèle Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Pourquoi c'est important* : Charger le modèle crée un objet `Document` en mémoire qui représente le **document Word de fusion et publipostage**. Si le fichier est introuvable, Aspose.Words lève une `FileNotFoundException`, donc l'utilisation de `Path.Combine` avec `AppContext.BaseDirectory` garantit un chemin fiable.

### Étape 2 – Créer et remplir un `DataTable`

```csharp
using System.Data;

// Step 2: Build a DataTable that matches the merge fields
DataTable dataTable = new DataTable();
dataTable.Columns.Add("FirstName");
dataTable.Columns.Add("LastName");

// Add rows – each row becomes one merged document instance
dataTable.Rows.Add("John", "Doe");
dataTable.Rows.Add("Jane", "Smith");
```

*Pourquoi c'est important* : Le `DataTable` sert de source de données pour l'opération **remplir le modèle Word**. Les noms de colonnes doivent correspondre exactement aux noms des champs de fusion dans le modèle ; sinon, le champ reste inchangé dans le résultat.

### Étape 3 – Exécuter la fusion et publipostage

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Lorsque vous **exécutez la fusion et publipostage**, Aspose.Words parcourt chaque `DataRow`, remplace les champs de fusion correspondants et écrit le résultat dans `doc`. La méthode lève une `ArgumentException` si un nom de colonne n'existe pas dans le modèle, ce qui vous aide à détecter les incohérences rapidement.

### Étape 4 – Enregistrer le résultat fusionné

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

En enregistrant le document, on écrit la sortie de **automatiser la fusion Word** sur le disque. Le fichier résultant contient un document continu avec toutes les lignes fusionnées séquentiellement. Si vous avez besoin de fichiers séparés par ligne, vous pouvez parcourir les lignes et cloner le modèle pour chaque itération (voir la section « Scénario avancé » ci‑dessous).

### Étape 5 – Vérifier l'opération

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

Le message de la console confirme que la fusion a réussi et indique où se trouve le fichier.

## Charger un modèle Word – meilleures pratiques

* **Chemins absolus vs relatifs** – Utilisez `Path.Combine(AppContext.BaseDirectory, "template.docx")` pour un déploiement fiable.  
* **Encodage** – Le modèle doit être un fichier Open XML `.docx` valide. Les fichiers binaires `.doc` sont également pris en charge mais peuvent nécessiter une conversion.  
* **Protection en lecture‑seule** – Si le modèle est en lecture‑seule, Aspose.Words le charge quand même, mais assurez‑vous que le chemin de sortie pointe vers un emplacement inscriptible.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Remplir le modèle Word avec des données dynamiques

Au‑delà d'un simple `DataTable`, vous pouvez fournir une collection d'objets CLR classiques. Aspose.Words associe automatiquement les noms de propriétés aux champs de fusion.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }
}

// Example usage
var people = new List<Person>
{
    new Person { FirstName = "Alice", LastName = "Brown" },
    new Person { FirstName = "Bob",   LastName = "White" }
};

Document doc = new Document(templatePath);
doc.MailMerge.Execute(people);
doc.Save(Path.Combine(AppContext.BaseDirectory, "merged_people.docx"));
```

Cette approche paraît plus naturelle lorsque vos données proviennent d'un ORM tel qu'Entity Framework.

## Automatiser la fusion Word pour les travaux par lots

Lorsque vous devez générer des milliers de lettres personnalisées chaque nuit, encapsulez la logique de fusion dans un service d'arrière‑plan ou une Azure Function planifiée. Points clés :

* **Réutiliser le modèle** – Chargez‑le une fois, puis clonez‑le pour chaque itération afin d'éviter des I/O répétés.  
* **Diffuser la sortie** – Utilisez `MemoryStream` pour éviter les I/O disque lorsque le résultat est envoyé directement par e‑mail ou vers un stockage cloud.  
* **Gérer les champs manquants** – Définissez `doc.MailMerge.UseNonMergeFields = true` pour laisser les champs inconnus intacts, ou consignez‑les pour une correction ultérieure.

```csharp
foreach (var person in people)
{
    // Clone the original template to keep it pristine
    Document clone = (Document)doc.Clone();

    // Execute the merge for a single record
    clone.MailMerge.Execute(new[] { person });

    // Write to a memory stream instead of a file
    using var stream = new MemoryStream();
    clone.Save(stream, SaveFormat.Docx);
    // Send `stream` to an email service or upload to Azure Blob Storage
}
```

## Exemple complet exécutable

Copiez le code ci‑dessous dans un nouveau projet console `.NET 6`, ajoutez le package NuGet `Aspose.Words`, et placez un fichier `template.docx` à la racine du projet.

```csharp
using System;
using System.Data;
using System.IO;
using Aspose.Words;

namespace MailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // -----------------------------------------------------------------
            // Step 1: Load the Word template that contains merge fields
            // -----------------------------------------------------------------
            string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
            Document doc = new Document(templatePath);

            // -----------------------------------------------------------------
            // Step 2: Build the data source (DataTable) for the merge fields
            // -----------------------------------------------------------------
            DataTable dataTable = new DataTable();
            dataTable.Columns.Add("FirstName");
            dataTable.Columns.Add("LastName");
            dataTable.Rows.Add("John", "Doe");
            dataTable.Rows.Add("Jane", "Smith");

            // -----------------------------------------------------------------
            // Step 3: Execute the mail‑merge – this is where we *execute mail merge*
            // -----------------------------------------------------------------
            doc.MailMerge.Execute(dataTable);

            // -----------------------------------------------------------------
            // Step 4: Save the merged document – the result of the *automate word merge* step
            // -----------------------------------------------------------------
            string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
            doc.Save(outputPath);

            // -----------------------------------------------------------------
            // Step 5: Verify the operation
            // -----------------------------------------------------------------
            Console.WriteLine($"Merged document saved to: {outputPath}");
        }
    }
}
```

**Sortie attendue**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Ouvrez `merged.docx` – vous verrez deux lettres, une pour **John Doe** et une autre pour **Jane Smith**, chacune avec les champs de fusion remplacés en conséquence.

## Questions fréquentes et gestion des cas limites

| Question | Answer |
|----------|--------|
| *Que se passe‑t‑il si un champ de fusion est absent du modèle ?* | `doc.MailMerge.Execute` lance une `ArgumentException`. Validez d'abord les noms de colonnes, ou définissez `doc.MailMerge.UseNonMergeFields = true` pour ignorer les champs manquants. |
| *Puis‑je fusionner des images ou du contenu riche ?* | Oui. Implémentez `doc.MailMerge.FieldMergingCallback` et appelez `DocumentBuilder.InsertImage` à l'intérieur du callback. |
| *Comment générer des fichiers séparés par ligne ?* | Parcourez `DataTable.Rows`, clonez le `Document` original pour chaque ligne, exécutez la fusion pour cette ligne unique, et appelez `Save` avec un nom de fichier unique. |
| *La fusion est‑elle thread‑safe ?* | La classe `Document` n'est **pas** thread‑safe. Créez une instance `Document` distincte par thread ou protégez la fusion avec un verrou. |

## Conclusion

Vous savez maintenant comment **exécuter la fusion et publipostage** en C# en chargeant un modèle Word, en le remplissant avec des données, et **automatiser la fusion Word** pour des scénarios à document unique ou par lots. À partir d'ici, vous pouvez expérimenter des callbacks personnalisés pour les images, diffuser la sortie vers des services cloud, ou intégrer la logique dans des workers d'arrière‑plan pour la génération de documents à grande échelle. Bon codage !

## Que devriez‑vous apprendre ensuite ?

Les tutoriels suivants couvrent des sujets étroitement liés qui s'appuient sur les techniques démontrées dans ce guide. Chaque ressource comprend des exemples de code complets et fonctionnels avec des explications pas à pas pour vous aider à maîtriser des fonctionnalités API supplémentaires et explorer des approches d'implémentation alternatives dans vos propres projets.

- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Move To Merge Field In Word Document](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Insert Document At Mail Merge](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}