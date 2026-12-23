---
category: general
date: 2026-12-20
description: Crie um documento Word em branco em Java com Aspose.Words e aprenda como
  inserir um botão de comando ActiveX, definir as dimensões do botão e salvar o arquivo.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: pt
lastmod: 2026-12-20
og_description: Criar documento Word em branco em Java usando Aspose.Words, inserir
  um botão de comando ActiveX, definir suas dimensões e salvar o resultado.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Criar documento Word em branco e adicionar botão ActiveX em Java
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
title: Criar documento Word em branco e adicionar botão ActiveX em Java
url: /pt/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar documento Word em branco e adicionar botão ActiveX em Java

Se você precisa **criar um documento Word em branco** em Java, este guia mostra como fazer isso usando Aspose.Words. Você também aprenderá **como inserir um botão ActiveX**, configurar seu tamanho e salvar o arquivo final. As etapas funcionam com qualquer JDK recente e a versão de avaliação gratuita do Aspose.Words for Java.

Criar um arquivo Word programaticamente evita formatação manual e permite a geração automatizada de relatórios. Ao final deste tutorial você terá um arquivo `.docx` que contém um botão de comando ActiveX rotulado “Click Me”.

## Pré‑requisitos

- Java 17 ou superior instalado
- Maven ou Gradle para gerenciamento de dependências
- Uma licença do Aspose.Words for Java (ou a versão de avaliação)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Conhecimento básico de programação Java

> **Dica profissional:** Quando você executar o exemplo pela primeira vez, o Aspose.Words grava um arquivo de licença temporário. Mantenha o arquivo ao lado do seu JAR compilado para evitar avisos de avaliação.

## Criar documento Word em branco com Aspose.Words

O primeiro passo é instanciar um objeto `Document`. Um `Document` vazio representa um novo arquivo Word que não contém parágrafos, tabelas ou outros elementos.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` fornece uma API fluente para adicionar conteúdo, inserir controles e navegar na árvore do documento. Neste ponto o arquivo ainda está na memória; nada foi gravado no disco.

## Como inserir botão ActiveX no documento Word

Aspose.Words expõe a classe `Forms2OleControl` para trabalhar com controles ActiveX legados. A chamada a seguir cria um controle **CommandButton** e posiciona o cursor no ponto de inserção.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

O método `insertForms2OleControl` retorna um manipulador que pode ser configurado antes de salvar o documento. Este é o núcleo de **como inserir botão activex** em um arquivo Word usando Java.

## Como definir as dimensões do botão

Um botão muito pequeno ou desalinhado parece amador. Você pode ajustar sua largura, altura e coordenadas via as propriedades do controle.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Essas quatro linhas respondem **como definir as dimensões do botão** de forma confiável. Os valores são expressos em pontos (1 pt = 1/72 polegada), que corresponde ao sistema de medição interno do Word.

## Definir a legenda do botão

O texto que aparece no botão é controlado pela propriedade `Caption`. Definir um rótulo claro melhora a usabilidade.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Você pode substituir `"Click Me"` por qualquer string que atenda à sua aplicação, como `"Submit"` ou `"Generate Report"`.

## Salvar e verificar o arquivo Word

Por fim, persista o documento no disco. O arquivo conterá a página em branco e o botão ActiveX recém‑inserido.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Depois de executar o programa, abra `output/CommandButton.docx` no Microsoft Word. Você deverá ver uma única página com um botão posicionado nas coordenadas especificadas. Clicar no botão no Word acionará o comportamento padrão do ActiveX (que normalmente não faz nada, a menos que você anexe uma macro).

### Saída esperada

- Um arquivo chamado `CommandButton.docx` localizado na pasta `output`.
- O documento contém uma página em branco.
- Um **CommandButton** ActiveX é exibido em (100 pt, 150 pt) com tamanho de 120 pt × 30 pt e a legenda “Click Me”.

## Exemplo completo, executável

Abaixo está o arquivo‑fonte completo que você pode copiar para sua IDE. Todas as importações necessárias estão incluídas, e o código segue a estrutura passo a passo descrita acima.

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

## Perguntas frequentes e casos especiais

| Pergunta | Resposta |
|----------|----------|
| **O botão funcionará em todas as versões do Word?** | O CommandButton é um controle ActiveX legado suportado pelas versões desktop do Word no Windows. Ele não aparece no Word para macOS ou no Word Online. |
| **Posso adicionar programaticamente uma macro de tratamento de clique?** | O Aspose.Words não incorpora código VBA. Você deve adicionar a macro manualmente ou via o modelo de objetos do Word após o documento ser gerado. |
| **E se eu precisar de um tipo de controle diferente?** | Substitua `Forms2OleControlType.COMMAND_BUTTON` por qualquer outro valor do enum, como `CHECK_BOX` ou `OPTION_BUTTON`. |
| **Como mudar a fonte ou a cor do botão?** | Use os métodos `setFontName`, `setFontSize` e `setForeColor` no objeto `Forms2OleControl`. |
| **Existe uma forma de inserir o botão em um documento existente?** | Carregue o arquivo existente com `new Document("Existing.docx")` e então siga os mesmos passos de inserção. |

## Próximos passos

- Explore técnicas de **create word document java** para adicionar tabelas, imagens e texto formatado.
- Combine o botão com uma macro VBA para executar ações personalizadas quando o usuário clicar nele.
- Use o recurso de mesclagem de correspondência (mail‑merge) do Aspose.Words para gerar cartas personalizadas que incluam controles ActiveX.
- Para soluções multiplataforma, considere usar Content Controls (`StructuredDocumentTag`) em vez de ActiveX, que são suportados no Word para a web.

---

Seguindo este tutorial você agora sabe como **criar um documento Word em branco**, **inserir um botão de comando ActiveX** e **definir as dimensões do botão** usando Java. A abordagem funciona com qualquer JDK recente e oferece controle total programático sobre arquivos Word, possibilitando a geração automatizada de documentos para relatórios, formulários e modelos interativos.


## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos estreitamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [How to insert command button in a Word document using Java](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [How to create blank word document with Aspose.Words for Java](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}