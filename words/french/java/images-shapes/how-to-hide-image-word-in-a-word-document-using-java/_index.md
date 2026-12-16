---
category: general
date: 2026-11-28
description: cacher le mot image dans un document Word avec Java – guide étape par
  étape incluant le code de masquage d’image, comment masquer une image, supprimer
  le mot image et rendre la forme invisible.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- hide image word
- how to hide picture
- remove image word
- make shape invisible
- hide picture code
language: fr
lastmod: 2026-11-28
og_description: cacher le mot image dans un document Word en utilisant Java. Suivez
  ce tutoriel pour apprendre le code de masquage d'image, comment masquer une image,
  supprimer le mot image et rendre la forme invisible.
og_image_alt: Screenshot of a Word document after hide image word operation
og_title: Masquer le mot image dans Word avec Java – guide complet du code
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: hide image word in a Word document with Java – step‑by‑step guide that
    includes hide picture code, how to hide picture, remove image word and make shape
    invisible.
  headline: How to hide image word in a Word document using Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- Word automation
title: Comment masquer le mot « image » dans un document Word à l'aide de Java
url: /fr/java/images-shapes/how-to-hide-image-word-in-a-word-document-using-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Comment masquer une image Word dans un document Word avec Java

Si vous devez **masquer une image Word** dans un document Word, ce guide vous montre exactement comment le faire avec Java. Vous apprendrez également **comment masquer une image** programmétiquement, verrez le **code de masquage d'image**, et comprendrez comment **supprimer une image Word** ou **rendre une forme invisible** lorsque cela est nécessaire.

Dans ce tutoriel, vous :

* Chargerez un fichier `.docx` avec Aspose.Words for Java.  
* Localiserez la première image (ou toute forme) dans le document.  
* Définirez la propriété `hidden` de la forme afin que l'image ne soit pas affichée dans l'interface utilisateur.  
* Enregistrerez le fichier modifié tout en préservant le reste du contenu.

Les étapes fonctionnent avec Aspose.Words 23.12 (la dernière version au moment de la rédaction) et nécessitent uniquement un runtime Java 8 ou supérieur.

## Prérequis

* Java 8 ou supérieur installé.  
* Maven ou Gradle pour la gestion des dépendances (l'exemple utilise Maven).  
* Bibliothèque Aspose.Words for Java – ajoutez la dépendance suivante à votre `pom.xml` :

```xml
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-words</artifactId>
    <version>23.12</version>
</dependency>
```

* Un document Word (`input.docx`) contenant au moins une image ou une forme que vous souhaitez masquer.

## Masquer une image Word avec Aspose.Words

Le cœur de la solution repose sur quelques appels d'API qui **masquent une image Word** en marquant la forme comme cachée. La même approche répond également à l'exigence **rendre une forme invisible**.

```java
import com.aspose.words.*;

public class HideImageWordExample {
    public static void main(String[] args) throws Exception {
        // Step 1: Load the Word document
        Document doc = new Document("YOUR_DIRECTORY/input.docx");

        // Step 2: Retrieve the first shape (e.g., a picture) in the document
        Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);
        if (picture == null) {
            System.out.println("No shape found – nothing to hide.");
            return;
        }

        // Step 3: Hide the shape so it will not be visible in the UI
        picture.setHidden(true);

        // Step 4: Save the modified document
        doc.save("YOUR_DIRECTORY/output.docx");
        System.out.println("Document saved. The image is now hidden.");
    }
}
```

### Pourquoi cela fonctionne

* `Document.getChild(NodeType.SHAPE, 0, true)` parcourt l'arbre du document et renvoie le premier nœud `Shape`, qui représente les images, dessins ou tout objet graphique.  
* `Shape.setHidden(true)` définit l'attribut *Hidden* sous‑jacent de Word. Les traitements de texte traitent les objets cachés comme invisibles dans l'interface tout en les conservant dans la structure du fichier, satisfaisant ainsi **rendre une forme invisible**.  
* L'enregistrement du document écrit l'attribut mis à jour dans le package `.docx`, de sorte que tout lecteur respectant le drapeau caché (par ex., Microsoft Word, LibreOffice) n'affichera pas l'image.

## Comment masquer une image programmétiquement

Si vous préférez cibler les images par nom, type d'image alternatif ou paragraphe spécifique, vous pouvez parcourir toutes les formes et ne masquer que celles qui correspondent. Cela illustre le modèle **comment masquer une image** et développe le **code de masquage d'image** de base.

```java
for (Shape shape : (Iterable<Shape>) doc.getChildNodes(NodeType.SHAPE, true)) {
    if (shape.getShapeType() == ShapeType.IMAGE) {
        // Optional: hide only pictures that contain a specific file name
        String fileName = shape.getImageData().getFileName();
        if (fileName != null && fileName.endsWith(".png")) {
            shape.setHidden(true);
        }
    }
}
```

*La boucle parcourt chaque forme, vérifie s'il s'agit d'une image, puis la masque selon des critères personnalisés. Ceci est utile lorsque vous devez **supprimer une image Word** uniquement sous certaines conditions.*

## Supprimer une image Word du document

Parfois, vous pouvez vouloir supprimer complètement l'image plutôt que de simplement la masquer. L'extrait suivant montre comment **supprimer une image Word** tout en conservant le texte environnant.

```java
// Remove the shape from its parent node
Node parent = picture.getParentNode();
if (parent != null) {
    parent.removeChild(picture);
}
```

*Supprimer le nœud élimine les données de l'image du package du document, ce qui peut réduire la taille du fichier si de nombreuses images sont retirées.*

## Rendre une forme invisible – options supplémentaires

Word prend également en charge une propriété *Visible* sur les formes. Définir `Visible` à `false` constitue une autre façon d'obtenir l'effet **rendre une forme invisible**, notamment pour les documents anciens qui ignorent le drapeau caché.

```java
picture.setVisible(false);
```

*Utilisez cette propriété lorsque vous rencontrez un document qui affiche encore les images cachées dans certains visionneurs.*

## Code de masquage d'image expliqué ligne par ligne

| Ligne | Explication |
|------|-------------|
| `Document doc = new Document("YOUR_DIRECTORY/input.docx");` | Charge le fichier source `.docx` en mémoire. |
| `Shape picture = (Shape) doc.getChild(NodeType.SHAPE, 0, true);` | Récupère la première forme (généralement la première image). |
| `picture.setHidden(true);` | Marque la forme comme cachée, remplissant l'exigence **masquer une image Word**. |
| `doc.save("YOUR_DIRECTORY/output.docx");` | Enregistre le document modifié sur le disque, en préservant l'attribut caché. |

L'exécution du programme produit `output.docx` où l'image originale est invisible dans l'interface de Word mais toujours présente dans le fichier, vous permettant de la rendre visible ultérieurement si besoin.

## Résultat attendu

Ouvrez `output.docx` dans Microsoft Word :

* L'image qui était initialement visible est maintenant omise de la vue page.  
* Si vous activez « Afficher le texte masqué » (Word → Options → Affichage), l'image cachée réapparaît, confirmant que la forme a seulement été masquée, pas supprimée.  

Ce comportement correspond à l'intention du **code de masquage d'image** et montre comment **rendre une forme invisible** sans perdre les données sous‑jacentes.

## Pièges courants et astuces professionnelles

* **Vérifications de nullité** – Vérifiez toujours que `doc.getChild(NodeType.SHAPE, …)` renvoie un objet non nul ; sinon vous obtiendrez une `NullPointerException`.  
* **Images multiples** – L'exemple masque uniquement la première forme. Utilisez le modèle d'itération de la section **comment masquer une image** lorsque les documents contiennent plusieurs images.  
* **Performance** – Pour les documents très volumineux, envisagez de ne charger que les sections nécessaires avec `LoadOptions` afin de réduire la consommation mémoire.  
* **Compatibilité** – Le drapeau caché est respecté par Word 2010 et versions ultérieures. Les visionneurs plus anciens peuvent encore afficher l'image ; dans ce cas, utilisez `setVisible(false)` comme solution de secours.

## Conclusion

Vous savez maintenant comment **masquer une image Word** dans un document Word avec Java, comment écrire le **code de masquage d'image**, et comment **supprimer une image Word** ou **rendre une forme invisible** lorsque votre scénario l'exige. En exploitant Aspose.Words for Java, la solution reste concise, fiable et facile à intégrer dans des pipelines d'automatisation plus larges.

**Prochaines étapes**

* Explorez l'API Aspose.Words pour masquer ou afficher conditionnellement des formes en fonction de métadonnées personnalisées.  
* Combinez cette technique avec la conversion de documents (par ex., DOCX → PDF) afin de produire des PDF propres sans graphiques cachés.  
* Consultez le modèle **comment masquer une image** pour d'autres types de fichiers tels qu'Excel ou PowerPoint en utilisant les bibliothèques Aspose correspondantes.

Bon codage !

## What Should You Learn Next?

The following tutorials cover closely related topics that build on the techniques demonstrated in this guide. Each resource includes complete working code examples with step-by-step explanations to help you master additional API features and explore alternative implementation approaches in your own projects.

- [Create new Word document with a hidden picture – step‑by‑step guide](/words/english/java/images-shapes/create-new-word-document-with-a-hidden-picture-step-by-step/)
- [Create Word Document Java – Insert and Hide Images with Aspose.Words](/words/english/java/images-shapes/create-word-document-java-insert-and-hide-images-with-aspose/)
- [How to hide shape in a Word document using Java](/words/english/java/images-shapes/how-to-hide-shape-in-a-word-document-using-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}