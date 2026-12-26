---
category: general
date: 2026-12-22
description: Apprenez comment créer un modèle d'IA personnalisé en Java avec Aspose.Words,
  intégrer un LLM local et modifier les paragraphes Word pour rendre le texte plus
  formel ou remplacer le texte du paragraphe.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Apprenez comment créer un modèle d'IA personnalisé en Java avec Aspose.Words,
  intégrer un LLM local et modifier les paragraphes Word pour rendre le texte plus
  formel ou remplacer le texte du paragraphe.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Créer un modèle d'IA personnalisé pour modifier les paragraphes Word en
  Java
schemas:
- author: Aspose
  dateModified: '2026-12-22'
  description: Learn how to create a custom AI model in Java with Aspose.Words, integrate
    a local LLM, and edit Word paragraphs to make text more formal or replace paragraph
    text.
  headline: Create custom AI model to edit Word paragraphs in Java
  type: TechArticle
- questions:
  - answer: Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.
    question: Can I use a local LLM?
  - answer: No, a local server works offline after it’s started.
    question: Do I need an internet connection?
  - answer: Version 23.9 or newer.
    question: Which Aspose.Words version is required?
  - answer: The paragraph style stays intact because we replace only the text runs.
    question: Will formatting be preserved?
  - answer: Under a minute for a typical 200‑word paragraph on a modern laptop.
    question: How long does the demo take?
  type: FAQPage
tags:
- custom AI model
- Aspose.Words
- Java AI integration
- Word paragraph editing
title: Créer un modèle d'IA personnalisé pour modifier les paragraphes Word en Java
url: /fr/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Créer un modèle IA personnalisé – modifier les paragraphes Word en Java

Vous avez déjà eu besoin de **create custom AI model** qui puisse peaufiner un paragraphe dans un fichier Word ? Peut-être avez‑vous un lot de contrats qui sonnent tous un peu trop décontractés, et vous aimeriez rendre le texte plus formel avec une seule ligne de code. La bonne nouvelle, c’est que vous pouvez faire exactement cela—sans services externes, sans SDK lourds, juste Aspose.Words pour Java et un point de terminaison compatible OpenAI.

Dans ce tutoriel, nous passerons en revue chaque étape nécessaire pour **create custom AI model**, le connecter à un serveur LLM local, puis l’utiliser pour *replace paragraph text* avec une version plus formelle. À la fin, vous disposerez d’un programme Java exécutable qui **edit paragraph with AI**, réécrit un paragraphe Word et enregistre le résultat sur le disque. Pas de superflu, juste une solution pratique que vous pouvez copier‑coller dans votre propre projet.

> **Ce dont vous aurez besoin**  
> • Java 17 ou plus récent (le code compile avec des versions antérieures, mais 17 est le meilleur compromis)  
> • Aspose.Words for Java 23.9 (ou la dernière version)  
> • Un serveur LLM compatible OpenAI en cours d’exécution (p. ex., Ollama, LocalAI) écoutant sur `http://localhost:8000/v1`  
> • Un document Word d’entrée (`input.docx`) placé dans un dossier que vous contrôlez  

Si vous vous demandez *why bother building a custom model* au lieu d’appeler directement OpenAI, la réponse est la flexibilité : vous contrôlez le point de terminaison, vous pouvez changer de modèle sans modifier le code, et vous gardez les clés d’API hors de votre dépôt source. Plongeons‑y.

## Réponses rapides
- **Puis-je utiliser un LLM local ?** Yes, just point `AiModelEndpoint` at `http://localhost:8000/v1`.  
- **Ai‑je besoin d’une connexion Internet ?** No, a local server works offline after it’s started.  
- **Quelle version d’Aspose.Words est requise ?** Version 23.9 or newer.  
- **Le formatage sera‑t‑il conservé ?** The paragraph style stays intact because we replace only the text runs.  
- **Combien de temps dure la démo ?** Under a minute for a typical 200‑word paragraph on a modern laptop.

## Qu’est‑ce que create custom AI model ?
`create custom AI model` désigne la configuration d’Aspose.Words pour appeler un modèle de langage externe compatible OpenAI que vous hébergez vous‑même. Cela vous permet d’effectuer des modifications pilotées par l’IA sans envoyer de données à un service cloud tiers, vous offrant un contrôle total sur la confidentialité, la latence et la version du modèle tout en gardant l’intégration simple.

## Pourquoi utiliser un LLM local pour modifier les paragraphes Word ?
Utiliser un LLM local vous donne un contrôle complet sur la confidentialité des données, la latence et la version du modèle. Aspose.Words peut communiquer avec n’importe quel point de terminaison qui suit le schéma de chat OpenAI, vous permettant de passer d’Ollama à Azure OpenAI en modifiant simplement une URL et une clé d’API.

## Create custom AI model – configuration et mise en place
Tout d’abord, nous devons indiquer à Aspose.Words où se trouve notre LLM. La classe `AiModelEndpoint` contient l’URL et la clé d’API facultative. Comme nous utilisons un serveur local, la clé peut être une chaîne vide, mais le paramètre est requis.

**Réponse directe :** Définissez un `AiModelEndpoint` avec l’URL du serveur local et une clé d’API vide ; cet objet indique à Aspose.Words où envoyer toutes les requêtes IA.

`AiModelEndpoint` est un conteneur simple qui stocke l’adresse du point de terminaison et le jeton d’authentification pour le service IA.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Astuce :** Si vous passez un jour à un modèle hébergé (p. ex., Azure OpenAI), il suffit de changer l’URL et la clé—aucune autre modification de code n’est nécessaire.

## Charger le document Word
Nous chargeons maintenant le fichier source en mémoire. `Document` peut lire les formats `.docx`, `.doc`, `.rtf` et bien d’autres, mais pour cet exemple nous nous en tenons à `.docx`.

**Réponse directe :** Instanciez un objet `Document` avec le chemin vers `input.docx` ; Aspose.Words charge le fichier dans un modèle d’objet manipulable.

`Document` est l’objet de niveau supérieur d’Aspose.Words qui représente un seul fichier Word en mémoire.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Assurez‑vous que `YOUR_DIRECTORY` pointe vers un dossier réel ; sinon vous rencontrerez une `FileNotFoundException`. Dans une application réelle, vous pourriez passer le chemin en argument de ligne de commande ou le lire depuis un fichier de configuration.

## Initialiser le modèle IA personnalisé
Nous créons un `AiModel` de type `CUSTOM` et lui attribuons le point de terminaison que nous avons défini précédemment. Cela indique à Aspose.Words de router tous les appels IA via notre propre serveur.

**Réponse directe :** Créez un `AiModel` avec `AiModelType.CUSTOM` et le `AiModelEndpoint` créé précédemment ; Aspose.Words utilisera ce modèle pour chaque appel `editText`.

`AiModel` encapsule le type de modèle, le point de terminaison et le nom de modèle facultatif, permettant à Aspose.Words de générer le payload JSON correct pour le LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` représente la configuration du modèle IA qu’Aspose.Words utilise lors de la communication avec le service de langage.

## Récupérer et réécrire le premier paragraphe
C’est ici que nous **make text more formal** réellement. Nous récupérons le premier paragraphe, envoyons son texte brut au modèle avec une invite, et recevons la version modifiée.

**Réponse directe :** Appelez `editText` sur le texte du premier paragraphe avec l’invite « Make it more formal » ; la méthode renvoie la chaîne révisée du LLM.

`editText` envoie un payload JSON tel que `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` au point de terminaison configuré et renvoie la réponse du modèle.  
```java
        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");
```

`editText` envoie le texte du paragraphe au modèle IA et renvoie le contenu révisé sous forme de chaîne brute.

**Pourquoi cela fonctionne :** Le LLM voit le paragraphe original et l’instruction, puis répond avec le texte révisé.

## Remplacer le contenu du paragraphe original
Nous **replace paragraph text** maintenant dans le modèle d’objet Word. Nous supprimons tous les `Run` existants (les morceaux de texte de bas niveau) et insérons un nouveau `Run` contenant la chaîne générée par l’IA.

**Réponse directe :** Supprimez tous les objets `Run` existants du paragraphe, puis ajoutez un nouveau `Run` contenant le texte généré par l’IA, en préservant le style du paragraphe.

`Run` représente une séquence contiguë de caractères avec le même formatage. En créant un nouveau `Run` à l’intérieur du `Paragraph` existant, vous conservez le style original tout en échangeant le texte.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` est un segment de texte avec un formatage uniforme au sein d’un paragraphe.

Attention à ne pas appeler `firstParagraph.setText()`—cette méthode supprimerait tout formatage. Utiliser `Run` préserve le style du paragraphe (titre, puce, etc.) tout en échangeant les caractères réels.

## Enregistrer le document modifié
Enfin, nous écrivons le document modifié sur le disque. Vous pouvez écraser le fichier original ou, comme nous le faisons ici, créer une nouvelle copie.

**Réponse directe :** Appelez `document.save("output.docx")` pour écrire les modifications ; Aspose.Words gère automatiquement toutes les conversions de format.

`Document.save` détermine le format de sortie à partir de l’extension du fichier, donc passer “output.docx” crée un fichier Word.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` écrit le document en mémoire dans un fichier au format spécifié.

Lorsque vous ouvrez `output.docx`, vous devriez voir le premier paragraphe sonner nettement plus formel. Si le LLM n’a pas suivi l’instruction parfaitement, vous pouvez ajuster l’invite ou essayer une version de modèle différente.

## Exemple complet fonctionnel
Voici le programme complet—copiez‑le dans `LlmDemo.java`, ajustez les chemins, et exécutez‑le avec `javac` + `java`.

**Réponse directe :** L’exemple complet réunit la configuration du point de terminaison, le chargement du document, l’initialisation du modèle IA, l’édition du texte et l’enregistrement—le tout dans une seule méthode `main`.  
```java
import com.aspose.words.*;
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required

        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");

        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);

        // Step 4: Retrieve the first paragraph and ask the model to rewrite it
        Paragraph firstParagraph = document.getFirstSection()
                                            .getBody()
                                            .getParagraphs()
                                            .get(0);
        String rewrittenText = llmModel.editText(
                firstParagraph.getText(),
                "Make it more formal");

        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));

        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

**Sortie attendue :** Ouvrez `output.docx` et vous verrez le paragraphe original transformé. Par exemple, une phrase décontractée comme “We’ll get the thing done soon.” pourrait devenir “We shall complete the task promptly.” Le libellé exact dépend du modèle que vous utilisez.

## Questions fréquentes & cas limites

### Que faire si mon document comporte plusieurs sections ?
Le code ci‑dessus ne touche que le *premier* paragraphe de la *première* section. Pour **edit paragraph with AI** sur tout le fichier, bouclez sur `document.getSections()` puis sur chaque `section.getBody().getParagraphs()`. N’oubliez pas d’ignorer les paragraphes vides, sinon le LLM recevra une chaîne vide et ne renverra rien.

### Comment gérer les paragraphes volumineux qui dépassent les limites de tokens ?
La plupart des LLM limitent l’entrée à environ 4 000 tokens. Si un paragraphe est exceptionnellement long, divisez‑le en morceaux plus petits avant d’appeler `editText`. Vous pouvez réutiliser la même instance `AiModel` ; il suffit de faire attention aux limites de débit de votre serveur local. Le fractionnement garantit que chaque requête reste dans la fenêtre de tokens du modèle et évite les erreurs de troncature.

### Puis‑je utiliser une instruction différente, comme “summarize” ou “translate to French” ?
Absolument. Le deuxième argument de `editText` est libre. Pour un résumé, vous pourriez passer `"Summarize in one sentence"`. Pour la traduction, `"Translate to French, keep the tone formal"` fonctionne tout aussi bien. Cette flexibilité vous permet de **replace paragraph text** pour de nombreux scénarios sans modifier le code.

### Que faire si mon serveur LLM nécessite HTTPS avec un certificat auto‑signé ?
`AiModelEndpoint` accepte une URL avec `https://`. Si le certificat n’est pas fiable, vous devrez configurer le contexte SSL de Java pour le faire confiance, ou exécuter le serveur avec un certificat valide. Cette configuration dépasse le cadre de ce tutoriel mais est bien documentée dans les guides SSL Java.

## Conseils pour une intégration prête pour la production

| Astuce | Pourquoi c’est important |
|-----|----------------|
| **Mettre en cache le point de terminaison** | Re‑créer `AiModelEndpoint` à chaque requête ajoute une surcharge. |
| **Éditions par lots** | Si vous avez de nombreux paragraphes, envoyez‑les dans une seule requête (p. ex., tableau JSON) pour réduire la latence. |
| **Valider la sortie du LLM** | Vérifiez toujours que la chaîne renvoyée n’est pas nulle ou vide avant l’insertion. |
| **Journaliser les invites et réponses** | Utile pour le débogage et la conformité lorsque vous réécrivez du texte juridique. |
| **Repli élégant** | Si le LLM est indisponible, revenez au paragraphe original ou à une réécriture heuristique simple. |

## Questions fréquemment posées

**Q : Puis‑je utiliser cette approche avec un LLM hébergé dans le cloud comme Azure OpenAI ?**  
Oui. Remplacez l’URL du point de terminaison par le point de terminaison Azure OpenAI et fournissez la clé API Azure dans le `AiModelEndpoint`. Le reste du code—y compris l’initialisation du modèle, les appels `editText` et la gestion du document—reste inchangé, vous permettant de passer entre services locaux et cloud avec un effort minimal.

**Q : Une licence commerciale est‑elle requise pour Aspose.Words ?**  
Une licence valide d’Aspose.Words est requise pour les déploiements en production ; sans elle vous verrez des filigranes d’évaluation et des fonctionnalités limitées. Pour le développement et les tests, vous pouvez utiliser la licence d’évaluation gratuite, qui donne un accès complet aux fonctionnalités pendant une période limitée.

**Q : Comment les performances évoluent‑elles avec de gros documents ?**  
Comme nous modifions un paragraphe à la fois et ne chargeons le document qu’une seule fois, l’utilisation de la mémoire reste faible même pour des fichiers de 500 pages. Le facteur dominant est la latence de chaque requête LLM, donc le traitement par lots ou l’utilisation d’un modèle local plus rapide peut améliorer considérablement le débit global.

**Q : Que faire si le LLM renvoie du balisage ou du HTML ?**  
La méthode `editText` renvoie du texte brut. Si votre modèle est configuré pour produire du HTML, vous devrez supprimer les balises (p. ex., avec Jsoup) avant d’insérer la chaîne dans le `Run`. Cela garantit que le document Word reste propre et exempt de balisage non souhaité.

**Q : Puis‑je cibler d’autres formats de fichier comme le PDF ?**  
Oui. Aspose.Words peut charger un PDF en tant que document, mais l’édition directe du texte PDF est limitée ; le convertir d’abord en DOCX donne les meilleurs résultats. Après l’édition, vous pouvez enregistrer le document au format PDF avec `document.save("output.pdf")`.

## Conclusion
Nous vous avons montré comment **create custom AI model** avec Aspose.Words, le connecter à un point de terminaison compatible OpenAI, puis **edit paragraph with AI** pour **make text more formal**. En suivant les six étapes—définir le point de terminaison, charger le document, initialiser le modèle, récupérer et réécrire le paragraphe, remplacer le contenu original et enregistrer le fichier—vous disposez désormais d’un modèle réutilisable pour le traitement Word piloté par l’IA en Java. Étendez ce modèle au traitement par lots, à la traduction multilingue ou à la révision automatisée de contrats, et vous débloquerez une puissante automatisation de documents sans jamais quitter votre base de code Java.

---

**Dernière mise à jour :** 2026-12-22  
**Testé avec :** Aspose.Words for Java 23.9  
**Auteur :** Aspose

## Tutoriels associés

- [Créer un document Word Java avec vérification grammaticale LLM personnalisée](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Intégrer l’IA avec l’API Aspose.Words pour Java pour automatiser le traitement des documents DOCX et PDF – IA & ML](/words/java/ai-machine-learning-integration/)
- [Traitement de texte Java Aspose Words](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}