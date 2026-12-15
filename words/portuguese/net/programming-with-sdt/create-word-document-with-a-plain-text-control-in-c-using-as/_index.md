---
category: general
date: 2026-11-28
description: Crie um documento do Word com um controle de texto simples rapidamente.
  Aprenda passo a passo como inserir um SDT de texto simples em um arquivo Word usando
  Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create word document
- insert plain text control
language: pt
lastmod: 2026-11-28
og_description: Crie um documento Word com um controle de texto simples em C#. Siga
  este guia completo para adicionar Tags de Documento Estruturado usando Aspose.Words.
og_image_alt: Screenshot showing a Word document with a plain‑text control inserted
og_title: Criar documento Word com um controle de texto simples – guia C#
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  headline: Create word document with a plain‑text control in C# using Aspose.Words
  type: TechArticle
- description: Create word document with a plain‑text control quickly. Learn step‑by‑step
    how to insert a plain text SDT in a Word file using Aspose.Words.
  name: Create word document with a plain‑text control in C# using Aspose.Words
  steps:
  - name: Why each part matters
    text: '| Line | Reason | |------|--------| | `new Document()` | Starts with a
      clean **create word document** canvas. | | `new DocumentBuilder(doc)` | Provides
      a fluent API for inserting nodes without manually managing the DOM. | | `new
      StructuredDocumentTag(..., SdtType.PlainText, ...)` | This is the core '
  - name: 4.1 Change the control type
    text: 'If you need a richer input (rich text, dropdown, checkbox), replace `SdtType.PlainText`
      with another enum value:'
  - name: 4.2 Set a default value instead of placeholder text
    text: '```csharp sdt.PlaceholderText = "Full name"; ```'
  - name: 4.3 Save to other formats
    text: 'Aspose.Words can export to PDF, HTML, and more:'
  - name: 4.4 Add the control inside an existing document
    text: 'If you already have a template (`Template.docx`), load it instead of creating
      a new `Document`:'
  type: HowTo
tags:
- Aspose.Words
- C#
- Word automation
- Structured Document Tag
title: Criar documento Word com um controle de texto simples em C# usando Aspose.Words
url: /pt/net/programming-with-sdt/create-word-document-with-a-plain-text-control-in-c-using-as/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar documento Word com um controle de texto simples em C# usando Aspose.Words

Se você precisa **criar documento Word** que contenha campos interativos, este guia mostra como **inserir controle de texto simples** (um Structured Document Tag, ou SDT) usando a biblioteca Aspose.Words. Ao final do tutorial você terá um arquivo `.docx` totalmente funcional com um controle de conteúdo de texto simples titulado, pronto para a entrada do usuário.

Criar um documento Word com um controle é uma necessidade comum para contratos, formulários e modelos de captura de dados. As etapas abaixo cobrem a configuração do projeto, explicação do código e variações opcionais para que você possa adaptar a solução aos seus próprios cenários.

---

## O que você precisará

- .NET 6.0 SDK ou superior (o código também funciona com .NET Framework 4.7+)
- Visual Studio 2022 (ou qualquer IDE C#)
- Aspose.Words for .NET 23.11 ou mais recente – você pode obter uma versão de avaliação gratuita ou uma cópia licenciada no [site da Aspose](https://products.aspose.com/words/net/).
- Familiaridade básica com C# e o conceito de Structured Document Tags (SDTs).

---

## Etapa 1: Configurar um novo projeto de console

Comece criando uma aplicação de console limpa. Isso isola o exemplo e facilita a execução.

```bash
dotnet new console -n WordSdtDemo
cd WordSdtDemo
dotnet add package Aspose.Words
```

O comando `dotnet add package` baixa a versão mais recente do pacote NuGet Aspose.Words, garantindo que você tenha as APIs necessárias para **criar documento Word**.

---

## Etapa 2: Escrever o programa C# completo

Crie um arquivo chamado `Program.cs` (ou substitua o gerado automaticamente) com o seguinte conteúdo. O código é autocontido, de modo que você pode copiar‑colar no seu projeto e executá‑lo imediatamente.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Markup;

namespace WordSdtDemo
{
    class Program
    {
        static void Main()
        {
            // ---------------------------------------------------------
            // 1️⃣ Initialize a blank Document object.
            // ---------------------------------------------------------
            Document doc = new Document();

            // ---------------------------------------------------------
            // 2️⃣ Create a DocumentBuilder to simplify node insertion.
            // ---------------------------------------------------------
            DocumentBuilder builder = new DocumentBuilder(doc);

            // ---------------------------------------------------------
            // 3️⃣ Build a plain‑text Structured Document Tag (SDT).
            // ---------------------------------------------------------
            // The SDT type PlainText creates a content control that
            // accepts only plain text. MarkupLevel.Block places it at
            // the paragraph level, which is ideal for form fields.
            StructuredDocumentTag sdt = new StructuredDocumentTag(
                doc,
                SdtType.PlainText,      // ← plain‑text control
                MarkupLevel.Block);     // ← block‑level tag

            // Give the control a meaningful title – this is the name
            // you’ll see in Word’s Content Controls pane.
            sdt.Title = "CustomerName";

            // Insert the SDT at the current cursor position.
            builder.InsertNode(sdt);

            // ---------------------------------------------------------
            // 4️⃣ Add placeholder text inside the control.
            // ---------------------------------------------------------
            // The placeholder helps end users understand what to type.
            builder.Writeln("Enter name here");

            // ---------------------------------------------------------
            // 5️⃣ Save the document to disk.
            // ---------------------------------------------------------
            string outputPath = "SDT.docx";
            doc.Save(outputPath);

            Console.WriteLine($"Word document saved to: {outputPath}");
        }
    }
}
```

### Por que cada parte importa

| Linha | Motivo |
|------|--------|
| `new Document()` | Inicia com uma tela limpa para **criar documento Word**. |
| `new DocumentBuilder(doc)` | Fornece uma API fluente para inserir nós sem gerenciar manualmente o DOM. |
| `new StructuredDocumentTag(..., SdtType.PlainText, ...)` | Esta é a operação central que **insere controle de texto simples** no arquivo. |
| `sdt.Title = "CustomerName"` | Títulos são usados pelo Word para identificar o controle programaticamente e para acessibilidade. |
| `builder.InsertNode(sdt)` | Posiciona o controle no local desejado no fluxo do documento. |
| `builder.Writeln("Enter name here")` | Fornece um placeholder útil; você pode substituí‑lo por qualquer valor padrão. |
| `doc.Save(outputPath)` | Persiste a operação de **criar documento Word** em um arquivo `.docx` que pode ser aberto no Microsoft Word ou em qualquer visualizador compatível. |

---

## Etapa 3: Executar o programa e verificar o resultado

Execute a aplicação:

```bash
dotnet run
```

Você deverá ver a saída no console:

```
Word document saved to: SDT.docx
```

Abra `SDT.docx` no Microsoft Word. Você notará um controle de conteúdo de texto simples titulado **CustomerName** contendo o texto **Enter name here**. O controle se comporta como uma caixa de texto comum, mas é reconhecido pelo Word como um Structured Document Tag, permitindo automação adicional (por exemplo, vinculação de dados ou envio de formulário).

---

## Etapa 4: Personalizações opcionais

### 4.1 Alterar o tipo de controle

Se precisar de uma entrada mais rica (texto formatado, lista suspensa, caixa de seleção), substitua `SdtType.PlainText` por outro valor do enum:

```csharp
// For a rich‑text control:
StructuredDocumentTag sdt = new StructuredDocumentTag(doc, SdtType.RichText, MarkupLevel.Block);
```

### 4.2 Definir um valor padrão em vez de texto placeholder

```csharp
sdt.PlaceholderText = "Full name";
```

### 4.3 Salvar em outros formatos

Aspose.Words pode exportar para PDF, HTML e muito mais:

```csharp
doc.Save("SDT.pdf");   // PDF output
doc.Save("SDT.html");  // HTML output
```

### 4.4 Adicionar o controle dentro de um documento existente

Se já possuir um modelo (`Template.docx`), carregue‑o em vez de criar um novo `Document`:

```csharp
Document doc = new Document("Template.docx");
```

Todas as etapas subsequentes permanecem idênticas, permitindo **inserir controle de texto simples** em qualquer arquivo Word pré‑existente.

---

## Armadilhas comuns e dicas profissionais

- **Licenciamento** – Aspose.Words funciona em modo de avaliação com marca d'água. Aplique uma licença válida antes de colocar o código em produção para remover a marca d'água e desbloquear o desempenho total.  
  ```csharp
  var license = new License();
  license.SetLicense("Aspose.Words.lic");
  ```
- **Compatibilidade de versão** – A API mostrada funciona com Aspose.Words 23.11+. Versões mais antigas podem usar construtores diferentes; consulte as notas de lançamento se encontrar erros de compilação.  
- **Segurança de threads** – Objetos `Document` não são seguros para uso simultâneo. Crie uma instância separada por thread ao gerar muitos documentos em paralelo.  
- **Convenções de nomenclatura** – Use valores de `Title` significativos para os SDTs; o painel de controle de conteúdo do Word exibe esses títulos, facilitando o processamento posterior (por exemplo, mala‑direta).

---

## Saída esperada

| Arquivo | Descrição |
|------|-------------|
| `SDT.docx` | Um arquivo Word contendo um único controle de conteúdo de texto simples titulado **CustomerName** com o texto placeholder **Enter name here**. |
| Console | Exibe o caminho de salvamento, confirmando que a operação de **criar documento Word** foi bem‑sucedida. |

Abaixo está uma captura de tela do documento resultante (a imagem é apenas ilustrativa; o controle real é interativo).

![Create word document with a plain‑text control](/images/sdt-screenshot.png "A Word document showing a plain‑text content control titled CustomerName")

*Texto alternativo da imagem: “Criar documento Word com um controle de texto simples exibido no Microsoft Word”.*

---

## Conclusão

Agora você sabe como **criar documento Word** programaticamente e **inserir controle de texto simples** usando Aspose.Words para .NET. O exemplo completo demonstra a configuração do projeto, as chamadas de API essenciais e várias opções de personalização que podem ser ampliadas para automação de formulários no mundo real.

---

## Próximos passos

- Explore outros tipos de SDT, como `DropdownList` ou `DatePicker`, para criar formulários mais ricos.  
- Combine esta abordagem com Aspose.Pdf para gerar relatórios multiformato que compartilhem o mesmo modelo de dados.  
- Investigue a estrutura XML do Word (`doc.MainDocumentPart`) se precisar manipular controles além da API de alto nível.  

Sinta‑se à vontade para experimentar o código, adaptar os títulos e integrar a solução em pipelines maiores de geração de documentos. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Create a blank Word document and insert a plain text content control with Aspose.Words for .NET (C#)](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-a-plain-text-content/)
- [How to insert a plain text content control in a Word document using the Aspose.Words API for .NET (C#)](/words/english/java/document-manipulation/how-to-insert-plain-text-content-control-in-a-word-document/)
- [How to Add Content Control and Create Word Document with Aspose – Complete](/words/english/net/programming-with-sdt/how-to-add-content-control-and-create-word-document-with-asp/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}