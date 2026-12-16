---
category: general
date: 2026-11-28
description: Aprenda a adicionar controles ActiveX em C# — inserir controle ActiveX,
  adicionar botão de comando e salvar o documento como DOCX. Guia passo a passo para
  arquivos Word interativos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: pt
lastmod: 2026-11-28
og_description: Como adicionar controles ActiveX em C# — inserir controle ActiveX,
  adicionar botão de comando e salvar o documento como DOCX. Siga este guia completo
  para arquivos Word interativos.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Como adicionar controles ActiveX a um documento do Word com C#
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
title: Como adicionar controles ActiveX a um documento Word com C#
url: /pt/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como adicionar controles ActiveX a um documento Word com C#

Se você precisa **como adicionar activex** a um arquivo Microsoft Word, este guia mostra os passos exatos. Você verá como inserir um controle ActiveX, adicionar um botão de comando e, finalmente, **salvar documento como docx** sem sair da IDE.

Adicionar um botão interativo a um documento Word é um requisito comum quando você quer que os usuários acionem macros ou processos externos diretamente do arquivo. Nas seções abaixo cobrimos tudo o que você precisa — incluindo pré‑requisitos, um código completo e dicas para lidar com casos de borda.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

* .NET 6.0 ou superior (o exemplo funciona com .NET Core e .NET Framework)
* Uma licença para **Aspose.Words for .NET** (a avaliação gratuita serve para testes)
* Visual Studio 2022 ou qualquer editor compatível com C#
* Familiaridade básica com C# e o modelo de objetos do Word

> **Dica profissional:** Instale o pacote NuGet Aspose.Words com `dotnet add package Aspose.Words` para evitar o manuseio manual de DLLs.

## Etapa 1: Configurar o projeto e importar namespaces

Crie um novo aplicativo de console e adicione as diretivas `using` necessárias. Esta etapa prepara o ambiente para trabalhar com documentos Word.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

O namespace `Aspose.Words` fornece as classes `Document`, `DocumentBuilder` e `Forms2OleControl` que usaremos para **inserir controle activex**.

## Etapa 2: Criar um documento Word vazio

A primeira linha executável do tutorial cria um novo objeto de documento vazio. Esse objeto representa todo o arquivo `.docx` na memória.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Criar um `Document` novo garante que nenhuma formatação oculta interfira no controle ActiveX que adicionaremos mais tarde.

## Etapa 3: Inicializar um DocumentBuilder

`DocumentBuilder` é a API fluente da Aspose.Words para inserção de conteúdo. Inicializá‑lo vincula o builder ao documento que acabamos de criar.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Ter um builder nos permite posicionar o cursor, adicionar parágrafos e, mais importante, **adicionar elementos de botão interativo**.

## Etapa 4: Inserir um botão de comando ActiveX

Agora realmente **adicionamos o botão de comando** — o controle ActiveX que aparece como um botão clicável dentro do Word. O método `InsertForms2OleControl` devolve um objeto `Forms2OleControl` que podemos configurar.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

O valor de enumeração `Forms2OleControlType.CommandButton` indica à Aspose.Words que crie um botão de comando padrão do Windows. Se precisar de outro controle (por exemplo, uma caixa de seleção), substitua a enumeração adequadamente.

### Por que usar Forms2OleControl?

* **Compatibilidade** – Controles ActiveX são totalmente suportados pelo Microsoft Word no Windows.
* **Interatividade** – Usuários podem clicar no botão para executar uma macro, abrir uma URL ou chamar um objeto COM.
* **Portabilidade** – O controle é armazenado dentro do pacote `.docx`, de modo que o arquivo permanece um único documento autônomo.

## Etapa 5: Configurar a legenda do botão

Um botão sem texto é confuso. O método `SetCaption` define o rótulo que o usuário final vê.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Você também pode ajustar outras propriedades, como tamanho, fonte ou nome da macro. Para uma demonstração rápida, a legenda “Click Me” é suficiente.

## Etapa 6: Salvar o documento como um arquivo DOCX

Finalmente, **salvamos o documento como docx**. O método `Save` grava a representação em memória no disco, incorporando o controle ActiveX dentro do arquivo.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

O arquivo `ActiveXExample.docx` agora contém um botão interativo que funciona no Microsoft Word (somente Windows). Ao abrir o arquivo no Word, será exibido um **adicionar botão interativo** clicável.

> **Observação:** Se você abrir o arquivo gerado no macOS ou no Office Online, o controle ActiveX aparecerá desativado porque essas plataformas não suportam ActiveX.

## Exemplo completo e executável

Juntando todas as peças, aqui está um programa completo que você pode copiar, colar e executar:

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

### Saída esperada

Executar o programa imprime:

```
Document created successfully: ActiveXExample.docx
```

Ao abrir `ActiveXExample.docx` no Microsoft Word (Windows), você verá um botão rotulado **Click Me**. Clicá‑lo não faz nada por padrão porque nenhuma macro está associada, mas o controle está totalmente funcional e pode ser conectado a uma macro VBA posteriormente.

## Variações comuns e casos de borda

| Cenário | Como lidar |
|----------|------------|
| **Adicionar uma macro ao botão** | Após inserir o controle, use o modelo de objetos do Word (`Microsoft.Office.Interop.Word`) para atribuir um nome de macro via `commandButton.MacroName = "MyMacro"` (requer interop COM). |
| **Alterar o tamanho do botão** | Chame `commandButton.SetSize(largura, altura)` onde largura e altura são medidos em pontos. |
| **Inserir outros tipos de ActiveX** | Substitua `Forms2OleControlType.CommandButton` por `Forms2OleControlType.CheckBox`, `ComboBox`, etc. |
| **Alvo em plataformas não‑Windows** | ActiveX é exclusivo do Windows; considere usar controles de conteúdo (`InsertContentControl`) para interatividade multiplataforma. |
| **Múltiplos botões em um documento** | Repita as etapas 3‑5 para cada botão, movendo o cursor do builder conforme necessário (`builder.Writeln();`). |

## Dicas avançadas para uma implementação robusta

* **Descartar objetos** – Envolva `Document` e `DocumentBuilder` em declarações `using` se estiver trabalhando dentro de uma aplicação maior, para liberar recursos não gerenciados rapidamente.
* **Compatibilidade de versão** – Aspose.Words 24.10+ suporta totalmente a inserção de ActiveX. Versões anteriores podem exigir chamadas de API diferentes.
* **Testes** – Sempre teste o DOCX gerado na versão alvo do Word, pois as configurações de segurança podem bloquear controles ActiveX por padrão.
* **Segurança** – Se você distribuir o documento externamente, assine a macro (se houver) e informe aos usuários que o arquivo contém componentes ActiveX.

## Conclusão

Agora você sabe **como adicionar activex** controles a um documento Word usando C#. O tutorial abordou a criação de um documento, **inserir controle activex**, **adicionar botão de comando**, personalizar a legenda do botão e **salvar documento como docx**. Com o código completo e executável, você pode começar a criar arquivos Word interativos para ferramentas internas, relatórios ou formulários de entrada de dados.

### Próximos passos

* Explore eventos de **adicionar botão interativo** vinculando uma macro VBA.
* Substitua o botão de comando por outros tipos de ActiveX, como **inserir controle activex** → `Forms2OleControlType.CheckBox`.
* Combine controles ActiveX com controles de conteúdo **Aspose.Words** para experiências de usuário mais ricas.
* Consulte a documentação do Aspose.Words sobre [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) para personalizações avançadas.

Sinta‑se à vontade para experimentar o código, adaptá‑lo ao seu fluxo de trabalho e compartilhar seus resultados nos comentários!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}