---
category: general
date: 2026-12-20
description: Execute mesclagem de correspondência em C# rapidamente – aprenda a carregar
  um modelo do Word, preenchê‑lo com dados e automatizar a mesclagem em minutos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- execute mail merge
- mail merge word document
- load word template
- fill word template
- automate word merge
language: pt
lastmod: 2026-12-20
og_description: Execute mesclagem de correspondência em C# para carregar um modelo
  do Word, preenchê‑lo com dados e automatizar a mesclagem. Siga o guia passo a passo
  para uma solução completa e executável.
og_image_alt: Screenshot of a C# console app performing a Word mail merge
og_title: Execute mesclagem de correspondência em C# – carregue, preencha e automatize
  um modelo do Word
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
title: How to execute mail merge in C# using a Word template
url: /pt/net/working-with-fields/how-to-execute-mail-merge-in-c-using-a-word-template/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como executar mesclagem de correspondência em C# usando um modelo Word

Se você precisa **executar mesclagem de correspondência** em uma aplicação .NET, este guia mostra como **carregar um modelo Word**, preenchê‑lo com um `DataTable`, e **automatizar a mesclagem de Word** com apenas algumas linhas de código. Seja gerando cartas personalizadas, faturas ou certificados, o padrão demonstrado aqui funciona para qualquer **documento Word de mesclagem de correspondência**.

Você concluirá o tutorial com um programa completo, pronto‑para‑executar, que cria um arquivo `.docx` mesclado a partir de um modelo. Os únicos pré‑requisitos são um SDK .NET recente e a biblioteca Aspose.Words for .NET.

## O que você aprenderá

* Como **carregar arquivos de modelo Word** com segurança.  
* Como **preencher campos do modelo Word** usando um `DataTable`.  
* Como **executar mesclagem de correspondência** com a API integrada `Document.MailMerge`.  
* Como **automatizar a mesclagem de Word** para processamento em lote ou trabalhos agendados.  
* Dicas para lidar com casos extremos, como campos ausentes ou conjuntos de dados grandes.

### Pré‑requisitos

| Requirement | Reason |
|-------------|--------|
| .NET 6.0 or later | Fornece recursos modernos da linguagem e suporte de longo prazo. |
| Aspose.Words for .NET (NuGet `Aspose.Words`) | Fornece a classe `Document` e a funcionalidade de mesclagem de correspondência. |
| A Word template (`template.docx`) containing merge fields like `«FirstName»` and `«LastName»` | A fonte do **documento Word de mesclagem de correspondência**. |
| Basic C# knowledge | Necessário para entender o fluxo do código. |

> **Dica profissional:** Mantenha seu modelo em uma pasta que faça parte do projeto e defina a propriedade *Copy to Output Directory* como *Copy always*; isso garante que o caminho funcione tanto no Visual Studio quanto após a publicação.

## Executar mesclagem de correspondência com Aspose.Words

O núcleo da solução é um fluxo de cinco etapas que espelha o trecho de código abaixo. Cada etapa é explicada, seguida por um programa completo e executável.

### Etapa 1 – Carregar o modelo Word

```csharp
using Aspose.Words;
using System.IO;

// Step 1: Load the template document that contains merge fields
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

*Por que isso importa*: Carregar o modelo cria um objeto `Document` em memória que representa o **documento Word de mesclagem de correspondência**. Se o arquivo não for encontrado, Aspose.Words lança uma `FileNotFoundException`, portanto usar `Path.Combine` com `AppContext.BaseDirectory` garante um caminho confiável.

### Etapa 2 – Criar e preencher um `DataTable`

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

*Por que isso importa*: O `DataTable` atua como a fonte de dados para a operação de **preenchimento do modelo Word**. Os nomes das colunas devem corresponder exatamente aos nomes dos campos de mesclagem no modelo; caso contrário, o campo permanece inalterado na saída.

### Etapa 3 – Executar a mesclagem de correspondência

```csharp
// Step 3: Perform the mail merge using the prepared DataTable
doc.MailMerge.Execute(dataTable);
```

Quando você **executa a mesclagem de correspondência**, Aspose.Words itera sobre cada `DataRow`, substitui os campos de mesclagem correspondentes e grava o resultado de volta em `doc`. O método lança uma `ArgumentException` se algum nome de coluna não existir no modelo, ajudando a detectar incompatibilidades cedo.

### Etapa 4 – Salvar o resultado mesclado

```csharp
// Step 4: Save the merged document to a new file
string outputPath = Path.Combine(AppContext.BaseDirectory, "merged.docx");
doc.Save(outputPath);
```

Salvar o documento grava a saída da **automatização da mesclagem de Word** no disco. O arquivo resultante contém um documento contínuo com todas as linhas mescladas sequencialmente. Se precisar de arquivos separados por linha, você pode percorrer as linhas e clonar o modelo para cada iteração (veja a seção “Cenário avançado” abaixo).

### Etapa 5 – Verificar a operação

```csharp
Console.WriteLine($"Merged document saved to: {outputPath}");
```

A mensagem no console confirma que a mesclagem foi bem‑sucedida e informa onde encontrar o arquivo.

## Carregar um modelo Word – boas práticas

* **Caminhos absolutos vs. relativos** – Use `Path.Combine(AppContext.BaseDirectory, "template.docx")` para implantação confiável.  
* **Codificação** – O modelo deve ser um `.docx` Open XML válido. Arquivos binários `.doc` também são suportados, mas podem exigir conversão.  
* **Proteção somente‑leitura** – Se o modelo for somente‑leitura, o Aspose.Words ainda o carrega, mas garanta que o caminho de saída aponte para um local gravável.

```csharp
string templatePath = Path.Combine(AppContext.BaseDirectory, "template.docx");
Document doc = new Document(templatePath);
```

## Preencher o modelo Word com dados dinâmicos

Além de um `DataTable` simples, você pode fornecer uma coleção de objetos CLR simples. O Aspose.Words mapeia nomes de propriedades para campos de mesclagem automaticamente.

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

Essa abordagem parece mais natural quando seus dados provêm de um ORM como o Entity Framework.

## Automatizar a mesclagem de Word para trabalhos em lote

Quando precisar gerar milhares de cartas personalizadas à noite, encapsule a lógica de mesclagem em um serviço em segundo plano ou em uma Azure Function agendada. Pontos principais:

* **Reutilizar o modelo** – Carregue‑o uma vez, depois clone‑o para cada iteração para evitar I/O repetido.  
* **Transmitir a saída** – Use `MemoryStream` para evitar I/O de disco quando o resultado for enviado diretamente por e‑mail ou armazenamento em nuvem.  
* **Lidar com campos ausentes** – Defina `doc.MailMerge.UseNonMergeFields = true` para manter campos desconhecidos intactos, ou registre‑os para correção posterior.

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

## Exemplo completo e executável

Copie o código abaixo para um novo projeto de console `.NET 6`, adicione o pacote NuGet `Aspose.Words` e coloque um arquivo `template.docx` na raiz do projeto.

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

**Saída esperada**

```
Merged document saved to: C:\YourProject\bin\Debug\net6.0\merged.docx
```

Abra `merged.docx` – você verá duas cartas, uma para **John Doe** e outra para **Jane Smith**, cada uma com os campos de mesclagem substituídos adequadamente.

## Perguntas comuns e tratamento de casos extremos

| Question | Answer |
|----------|--------|
| *E se um campo de mesclagem estiver ausente no modelo?* | `doc.MailMerge.Execute` lança uma `ArgumentException`. Valide os nomes das colunas primeiro, ou defina `doc.MailMerge.UseNonMergeFields = true` para ignorar campos ausentes. |
| *Posso mesclar imagens ou conteúdo rico?* | Sim. Implemente `doc.MailMerge.FieldMergingCallback` e chame `DocumentBuilder.InsertImage` dentro do callback. |
| *Como gerar arquivos separados por linha?* | Percorra `DataTable.Rows`, clone o `Document` original para cada linha, execute a mesclagem para essa única linha e chame `Save` com um nome de arquivo exclusivo. |
| *A mesclagem é segura para threads?* | A classe `Document` **não** é segura para threads. Crie uma instância separada de `Document` por thread ou proteja a mesclagem com um lock. |

## Conclusão

Agora você sabe como **executar mesclagem de correspondência** em C# carregando um modelo Word, preenchendo‑o com dados, e **automatizando a mesclagem de Word** para cenários de documento único e em lote. A partir daqui você pode experimentar callbacks personalizados para imagens, transmitir a saída para serviços de nuvem ou integrar a lógica em workers em segundo plano para geração de documentos em grande escala. Feliz codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos estreitamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [Como fazer Mail Merge e converter DOCX para PDF em C# – Guia completo da Aspose](/words/english/net/basic-conversions/how-to-mail-merge-and-convert-docx-to-pdf-in-c-complete-aspo/)
- [Mover para o campo de mesclagem em documento Word](/words/english/net/add-content-using-documentbuilder/move-to-merge-field/)
- [Inserir documento na mesclagem de correspondência](/words/english/net/clone-and-combine-documents/insert-document-at-mail-merge/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}