---
category: general
date: 2026-11-28
description: Aprenda como inserir um botão de comando ActiveX em um documento Word
  usando C#. Adicione o botão de comando, defina a legenda do botão e gere um botão
  interativo com Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: pt
lastmod: 2026-11-28
og_description: Como inserir um botão de comando ActiveX em um documento Word usando
  C#. Siga o guia passo a passo para adicionar um botão, definir sua legenda e gerar
  um botão interativo.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Como inserir um botão ActiveX em um documento Word (C#) – guia completo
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
title: Como inserir um botão ActiveX em um documento Word (C#)
url: /pt/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como inserir um botão ActiveX em um documento Word (C#)

Se você precisa saber **como inserir ActiveX** controles em um arquivo Word, este guia mostra os passos exatos com Aspose.Words para .NET. Você **adicionará um botão de comando**, **definirá a legenda do botão** e **gerará um botão interativo** que funciona quando o documento é aberto.

Criar um botão interativo em um documento Word é útil para formulários, modelos ou qualquer cenário em que os usuários finais precisem disparar uma macro ou ação externa. As seções a seguir conduzem você por todos os detalhes, desde a configuração do projeto até o teste do arquivo *.docx* final.

## Pré-requisitos

Antes de começar, certifique‑se de que você tem:

- .NET 6.0 SDK ou posterior instalado  
- Visual Studio 2022 (ou qualquer IDE que suporte C#)  
- Uma licença ativa do Aspose.Words para .NET (a avaliação gratuita funciona para testes)  
- Familiaridade básica com C# e conceitos de documentos Word  

Nenhum pacote NuGet adicional é necessário além do **Aspose.Words**.

## Etapa 1: Configurar Aspose.Words no seu projeto

1. Crie um novo projeto de console:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Adicione o pacote Aspose.Words:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Abra o arquivo `Program.cs` gerado; você escreverá todo o código lá para simplificar.

> **Dica profissional:** Se você possui uma licença paga, chame `License license = new License(); license.SetLicense("Aspose.Words.lic");` no início do `Main` para evitar marcas d'água de avaliação.

## Etapa 2: Criar um novo documento em branco

A primeira parte de **como inserir ActiveX** é ter um objeto `Document` para trabalhar.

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

`DocumentBuilder` posiciona o cursor, insere texto, imagens e, importante para nós, controles ActiveX.

## Etapa 3: Adicionar botão de comando (etapa “adicionar botão de comando”)

Controles ActiveX são inseridos através do método `InsertForms2OleControl`. Aqui colocamos um **botão de comando** em uma localização específica na página.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

O valor do enum `OleControlType.CommandButton` indica ao Aspose.Words que deve criar um botão que pode disparar eventos de clique quando o documento for aberto no Word.

## Etapa 4: Definir a legenda do botão (etapa “definir legenda do botão”)

Um botão sem rótulo é confuso. Use a propriedade `Caption` para definir o texto que os usuários verão.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Você também pode ajustar outras propriedades visuais como `ForeColor`, `BackColor` ou `Font`. Essas propriedades fazem parte da classe `Forms2OleControl` e se comportam como controles padrão do WinForms.

## Etapa 5: Salvar o documento contendo o botão

Agora que o botão está configurado, persista o documento no disco.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Ao abrir `CommandButton.docx` no Microsoft Word, você verá um botão clicável rotulado **Click Me!**. Se a segurança de macros permitir, clicar no botão disparará a Ação padrão (que você pode vincular posteriormente a uma macro VBA).

## Etapa 6: Gerar botão interativo – testando o resultado

Para confirmar que o botão é realmente interativo:

1. Abra o arquivo salvo no Microsoft Word.  
2. Se o **Modo de Design** estiver desativado, você verá um botão normal que pode ser clicado.  
3. Ative o **Modo de Design** (Desenvolvedor → Modo de Design) para editar suas propriedades ou atribuir uma macro.

> **Por que isso funciona:** O controle ActiveX é armazenado como um objeto OLE dentro do pacote *.docx*. O Word interpreta os dados OLE e renderiza o controle em tempo de execução, fornecendo um elemento de UI ao vivo e interativo.

## Armadilhas comuns ao aprender como inserir ActiveX

| Sintoma | Causa | Solução |
|---------|-------|-----|
| O botão não aparece no Word | As coordenadas do retângulo estão fora das margens da página | Use `builder.PageSetup` para obter as dimensões da página e mantenha o retângulo dentro delas |
| A legenda está vazia | Propriedade `Caption` definida após salvar o documento | Sempre defina `Caption` **antes** de chamar `doc.Save` |
| Aviso de segurança ao abrir | Configurações de segurança de macro/ActiveX do Word | Instrua os usuários a habilitar controles ActiveX para o local do documento, ou assine digitalmente o documento |
| Controle parece distorcido | Proporção de largura/altura incorreta | Ajuste os valores de `RectangleF` para manter uma proporção adequada (ex.: 120 × 30 pontos) |

## Código‑fonte completo – criar documento Word com botão em um único arquivo

Abaixo está o programa completo e executável que demonstra **como inserir ActiveX**, **adicionar botão de comando**, **definir a legenda do botão** e **gerar botão interativo**. Salve como `Program.cs` e execute `dotnet run`.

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

**Saída esperada:** Após executar o programa, o console exibe o caminho do arquivo, e ao abrir o `CommandButton.docx` gerado você verá um botão rotulado **Click Me!** posicionado a 100 pt da borda esquerda e superior da página.

## Expanda a solução – próximos passos

Agora que você sabe **como inserir ActiveX** e tem um exemplo funcional de **criar documento Word com botão**, pode explorar:

- **Atribuir uma macro VBA** ao botão (`commandButton.OnClick = "MyMacro"` via editor de macros do Word)  
- **Adicionar outros controles ActiveX** como `CheckBox`, `ComboBox` ou `TextBox` (alterando o enum `OleControlType`)  
- **Estilizar o botão**

## O que você deve aprender a seguir?


Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [How to add ActiveX button in a Word document with Aspose.Words](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Create Word Document with ActiveX Button – C# Guide](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}