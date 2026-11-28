---
category: general
date: 2026-11-28
description: Como mesclar um documento com Aspose.Words e criar arquivos de documentos
  mesclados rapidamente, substituir marcadores de posição e dividir seções do docx.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to mail merge
- create merged document
- how to use aspose
- how to split docx
- aspose words mail merge
language: pt
lastmod: 2026-11-28
og_description: Como fazer mesclagem de correspondência de um documento com Aspose.Words,
  criar documento mesclado, substituir marcadores de posição e dividir arquivos docx
  de forma eficiente.
og_image_alt: Screenshot of Aspose.Words mail merge workflow in Visual Studio
og_title: Como fazer mesclagem de correspondência de um documento com Aspose.Words
schemas:
- author: Aspose
  dateModified: '2026-11-28'
  description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  headline: How to mail merge a document with Aspose.Words
  type: TechArticle
- description: How to mail merge a document with Aspose.Words and create merged document
    files quickly, replace placeholders, and split docx sections.
  name: How to mail merge a document with Aspose.Words
  steps:
  - name: – Prepare the data source
    text: '```csharp // An anonymous type array represents the data rows. // Each
      property name must match a merge field in the template. var people = new[] {
      new { Name = "John", Age = 30 }, new { Name = "Anna", Age = 28 } }; ```'
  - name: – Execute the mail merge
    text: '```csharp using Aspose.Words.LowCode;'
  - name: – Define placeholder mappings
    text: '```csharp var placeholderMap = new Dictionary<string, string> { { "{{Company}}",
      "Acme Corp" }, { "{{LogoUrl}}", "https://example.com/logo.png" } }; ```'
  - name: – Run the replacer
    text: '```csharp var replacer = new Replacer();'
  - name: – Call the splitter
    text: '```csharp var splitter = new Splitter();'
  type: HowTo
tags:
- Aspose.Words
- mail merge
- document automation
title: Como fazer mesclagem de correspondência de um documento com Aspose.Words
url: /pt/net/find-and-replace-text/how-to-mail-merge-a-document-with-aspose-words/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como fazer mail merge de um documento com Aspose.Words

Se você precisa **fazer mail merge** de dados em um modelo Word, este guia mostra uma solução completa de ponta a ponta. Você aprenderá como criar arquivos de documentos mesclados, substituir marcadores em massa e dividir um DOCX grande por títulos — tudo com a API LowCode do Aspose.Words.

O tutorial cobre três tarefas do mundo real:

1. Fazer mail merge de um array simples de objetos em um modelo.  
2. Executar substituição em massa de marcadores no arquivo mesclado.  
3. Dividir um DOCX grande em arquivos separados com base nos níveis de título.  

Nenhuma ferramenta externa é necessária; o único pré‑requisito é um ambiente de desenvolvimento .NET (Visual Studio 2022 ou superior) e uma licença do Aspose.Words for .NET.

![Aspose.Words mail merge workflow in Visual Studio](image.png)

---

## Como fazer mail merge de um documento com Aspose.Words

Mail merge insere linhas de dados em campos de mesclagem pré‑definidos dentro de um modelo Word. A classe LowCode `MailMerger` abstrai o manuseio de baixo nível do OpenXML, permitindo que você se concentre nos dados.

### Etapa 1 – Preparar a fonte de dados

```csharp
// An anonymous type array represents the data rows.
// Each property name must match a merge field in the template.
var people = new[]
{
    new { Name = "John", Age = 30 },
    new { Name = "Anna", Age = 28 }
};
```

> **Por que isso importa:** Os nomes das propriedades (`Name`, `Age`) mapeiam diretamente para campos de mesclagem como `{{Name}}` e `{{Age}}` em `Template.docx`. Se um campo estiver ausente, o Aspose.Words deixa o marcador intacto, o que ajuda a identificar incompatibilidades rapidamente.

### Etapa 2 – Executar o mail merge

```csharp
using Aspose.Words.LowCode;

// Create the merger instance.
var mailMerger = new MailMerger();

// Perform the merge.
//   1️⃣ Input template path
//   2️⃣ Data source (people array)
//   3️⃣ Output path for the merged document
mailMerger.Execute(
    "YOUR_DIRECTORY/Template.docx",
    people,
    "YOUR_DIRECTORY/Result.docx");
```

> **Resultado:** `Result.docx` agora contém uma página separada para cada pessoa, com os campos de mesclagem substituídos pelos valores correspondentes.

#### Dica profissional
Se o seu modelo contém seções repetíveis (por exemplo, uma linha de tabela), coloque os campos de mesclagem dentro de um **controle de conteúdo repetível**. O Aspose.Words expande automaticamente o controle para cada linha de dados.

---

## Como criar documento mesclado com substituição em massa de marcadores

Após o mail merge, pode ser necessário inserir valores corporativos (URL do logotipo, nome da empresa, etc.) que não fazem parte da fonte de dados. A classe `Replacer` lida com a substituição em massa de marcadores de forma eficiente.

### Etapa 3 – Definir o mapeamento de marcadores

```csharp
var placeholderMap = new Dictionary<string, string>
{
    { "{{Company}}", "Acme Corp" },
    { "{{LogoUrl}}", "https://example.com/logo.png" }
};
```

> **Por que usar um dicionário:** Ele fornece tempo de busca O(1) para cada marcador, tornando a passagem de substituição linear em relação ao tamanho do documento.

### Etapa 4 – Executar o replacer

```csharp
var replacer = new Replacer();

replacer.Replace(
    "YOUR_DIRECTORY/Result.docx",   // source document (the merged file)
    placeholderMap,                // map of placeholders → values
    "YOUR_DIRECTORY/Replaced.docx" // output document with replacements
);
```

> **Resultado:** `Replaced.docx` contém o nome da empresa e a URL do logotipo em todas as ocorrências de `{{Company}}` e `{{LogoUrl}}`.

#### Armadilha comum
Os marcadores devem estar **exatamente** como aparecem no documento, incluindo chaves e sensibilidade a maiúsculas/minúsculas. Uma chave incompatível deixa o marcador inalterado silenciosamente.

---

## Como dividir arquivos docx por título usando Aspose.Words

Contratos ou relatórios grandes costumam ser organizados com estilos de título (Heading 1, Heading 2, …). Dividir esse documento em seções individuais simplifica o processamento posterior.

### Etapa 5 – Chamar o divisor

```csharp
var splitter = new Splitter();

splitter.SplitByHeading(
    "YOUR_DIRECTORY/LargeDocument.docx", // document to split
    "YOUR_DIRECTORY/OutputFolder");      // folder where each split file is saved
```

> **O que acontece:** A API varre o arquivo fonte em busca de parágrafos de título. Para cada título, cria um novo DOCX que começa com esse título e inclui todo o conteúdo subsequente até o próximo título do mesmo nível.

#### Tratamento de casos extremos
* **Títulos aninhados:** Se você tem Heading 2 sob um Heading 1, o divisor cria arquivos separados para cada Heading 2, preservando a hierarquia dentro de cada arquivo.  
* **Seções vazias:** O divisor ignora títulos que não têm conteúdo após eles, evitando arquivos de zero bytes.

---

## Como usar a API LowCode do Aspose.Words em um projeto real

A seguir, um aplicativo console mínimo e **executável** que une as três etapas. Copie o código para um novo projeto console .NET 6, substitua `YOUR_DIRECTORY` por um caminho absoluto ou relativo e execute.

```csharp
using System;
using System.Collections.Generic;
using Aspose.Words.LowCode;

namespace AsposeMailMergeDemo
{
    class Program
    {
        static void Main()
        {
            // 1️⃣ Mail merge
            var people = new[]
            {
                new { Name = "John", Age = 30 },
                new { Name = "Anna", Age = 28 }
            };

            var mailMerger = new MailMerger();
            mailMerger.Execute(
                "Docs/Template.docx",
                people,
                "Docs/Result.docx");

            // 2️⃣ Bulk placeholder replacement
            var placeholderMap = new Dictionary<string, string>
            {
                { "{{Company}}", "Acme Corp" },
                { "{{LogoUrl}}", "https://example.com/logo.png" }
            };

            var replacer = new Replacer();
            replacer.Replace(
                "Docs/Result.docx",
                placeholderMap,
                "Docs/Replaced.docx");

            // 3️⃣ Split large document by heading
            var splitter = new Splitter();
            splitter.SplitByHeading(
                "Docs/LargeDocument.docx",
                "Docs/SplitOutput");

            Console.WriteLine("All operations completed successfully.");
        }
    }
}
```

**Saída esperada**

```
All operations completed successfully.
```

O console confirma que as três operações foram concluídas sem exceções. Abra a pasta `Docs` para verificar:

* `Result.docx` – apenas dados mesclados.  
* `Replaced.docx` – dados mesclados + marcadores da empresa.  
* `SplitOutput\*.docx` – um arquivo por título de `LargeDocument.docx`.

---

## Conclusão

Agora você sabe **como fazer mail merge** de dados com Aspose.Words, **criar documentos mesclados**, substituir marcadores em massa e **como dividir arquivos docx** por título. A API LowCode elimina a boilerplate do OpenXML enquanto mantém o código legível e fácil de manter.

**Próximos passos**

* Explore **como usar aspose** para recursos avançados como campos condicionais, inserção de imagens ou conversão para PDF.  
* Combine o divisor com um serviço em segundo plano para processar contratos recebidos automaticamente.  
* Experimente fontes de dados personalizadas (por exemplo, `DataTable` ou JSON) para ampliar os cenários de **criar documento mesclado**.

Sinta-se à vontade para adaptar o exemplo aos seus próprios modelos, modelos de dados e estruturas de pastas. Boa automação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui código completo e funcional com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [How to replace placeholders in docx files with Aspose.Words](/words/english/net/find-and-replace-text/how-to-replace-placeholders-in-docx-files-with-aspose-words/)
- [How to Mail Merge and Convert DOCX to PDF in C# – Complete Aspose Guide](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [How to Merge Multiple DOCX Files Using Aspose.Words for Java](/words/english/java/document-merging/using-document-merging/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}