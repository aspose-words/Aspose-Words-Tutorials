---
category: general
date: 2026-12-22
description: Aprenda como criar um modelo AI personalizado em Java com Aspose.Words,
  integrar um LLM local e editar parágrafos do Word para tornar o texto mais formal
  ou substituir o texto do parágrafo.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Aprenda como criar um modelo AI personalizado em Java com Aspose.Words,
  integrar um LLM local e editar parágrafos do Word para tornar o texto mais formal
  ou substituir o texto do parágrafo.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Criar modelo AI personalizado para editar parágrafos do Word em Java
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
title: Criar modelo AI personalizado para editar parágrafos do Word em Java
url: /pt/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Criar modelo de IA personalizado – editar parágrafos do Word em Java

Já precisou **create custom AI model** que possa aprimorar um parágrafo dentro de um arquivo Word? Talvez você tenha um lote de contratos que soam um pouco informais demais, e gostaria de tornar o texto mais formal com uma única linha de código. A boa notícia é que você pode fazer exatamente isso — sem serviços externos, sem SDKs pesados, apenas Aspose.Words for Java e um endpoint compatível com OpenAI.

Neste tutorial vamos percorrer cada passo necessário para **create custom AI model**, conectá‑lo a um servidor LLM local e, em seguida, usá‑lo para *substituir o texto do parágrafo* por uma versão mais formal. Ao final, você terá um programa Java executável que **edit paragraph with AI**, reescreve um parágrafo do Word e salva o resultado de volta ao disco. Sem enrolação, apenas uma solução prática que você pode copiar‑colar para o seu próprio projeto.

> **O que você precisará**  
> • Java 17 ou superior (o código compila em versões anteriores, mas 17 é o ponto ideal)  
> • Aspose.Words for Java 23.9 (ou a versão mais recente)  
> • Um servidor LLM compatível com OpenAI em execução (por exemplo, Ollama, LocalAI) escutando em `http://localhost:8000/v1`  
> • Um documento Word de entrada (`input.docx`) colocado em uma pasta que você controla  

Se você está se perguntando *por que construir um modelo personalizado* em vez de chamar a OpenAI diretamente, a resposta é flexibilidade: você controla o endpoint, pode trocar de modelo sem alterações no código e mantém quaisquer chaves de API fora do seu repositório de código. Vamos mergulhar.

## Respostas rápidas
- **Posso usar um LLM local?** Sim, basta apontar `AiModelEndpoint` para `http://localhost:8000/v1`.  
- **Preciso de conexão com a internet?** Não, um servidor local funciona offline após ser iniciado.  
- **Qual versão do Aspose.Words é necessária?** Versão 23.9 ou superior.  
- **A formatação será preservada?** O estilo do parágrafo permanece intacto porque substituímos apenas as execuções de texto.  
- **Quanto tempo a demonstração leva?** Menos de um minuto para um parágrafo típico de 200 palavras em um laptop moderno.

## O que é create custom AI model?
`create custom AI model` refere‑se à configuração do Aspose.Words para chamar um modelo de linguagem externo, compatível com OpenAI, que você hospeda. Isso permite executar edições impulsionadas por IA sem enviar dados a um serviço de nuvem de terceiros, dando controle total sobre privacidade, latência e versionamento do modelo, mantendo a integração simples.

## Por que usar um LLM local para editar parágrafos do Word?
Usar um LLM local oferece controle total sobre privacidade dos dados, latência e versionamento do modelo. Aspose.Words pode conversar com qualquer endpoint que siga o esquema de chat da OpenAI, então você pode mudar de Ollama para Azure OpenAI alterando apenas uma URL e a chave da API.

## Create custom AI model – configuração e preparação

Primeiro precisamos dizer ao Aspose.Words onde nosso LLM está. A classe `AiModelEndpoint` contém a URL e a chave de API opcional. Como estamos usando um servidor local, a chave pode ser uma string vazia, mas o parâmetro é obrigatório.

**Resposta direta:** Defina um `AiModelEndpoint` com a URL do servidor local e uma chave de API vazia; esse objeto informa ao Aspose.Words onde enviar todas as solicitações de IA.

`AiModelEndpoint` é um contêiner simples que armazena o endereço do endpoint e o token de autenticação para o serviço de IA.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

> **Dica profissional:** Se você mudar para um modelo hospedado (por exemplo, Azure OpenAI), basta alterar a URL e a chave — nenhuma outra mudança de código será necessária.

## Carregar o documento Word

Agora trazemos o arquivo fonte para a memória. `Document` pode ler `.docx`, `.doc`, `.rtf` e muitos outros formatos, mas para este exemplo usamos `.docx`.

**Resposta direta:** Instancie um objeto `Document` com o caminho para `input.docx`; Aspose.Words carrega o arquivo em um modelo de objeto manipulável.

`Document` é o objeto de nível superior do Aspose.Words que representa um único arquivo Word na memória.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Certifique‑se de que `YOUR_DIRECTORY` aponta para uma pasta real; caso contrário, você receberá um `FileNotFoundException`. Em um aplicativo real, você pode passar o caminho como argumento de linha de comando ou lê‑lo de um arquivo de configuração.

## Inicializar o modelo de IA personalizado

Criamos um `AiModel` do tipo `CUSTOM` e fornecemos o endpoint que definimos anteriormente. Isso indica ao Aspose.Words para rotear todas as chamadas de IA através do nosso próprio servidor.

**Resposta direta:** Construa um `AiModel` com `AiModelType.CUSTOM` e o `AiModelEndpoint` criado antes; o Aspose.Words usará esse modelo para cada chamada `editText`.

`AiModel` encapsula o tipo de modelo, endpoint e nome opcional do modelo, permitindo que o Aspose.Words gere o payload JSON correto para o LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` representa a configuração do modelo de IA que o Aspose.Words usa ao se comunicar com o serviço de linguagem.

## Recuperar e reescrever o primeiro parágrafo

É aqui que realmente **torna o texto mais formal**. Pegamos o primeiro parágrafo, enviamos seu texto bruto ao modelo com um prompt e recebemos a versão editada.

**Resposta direta:** Chame `editText` no texto do primeiro parágrafo com o prompt “Make it more formal”; o método retorna a string revisada do LLM.

`editText` envia um payload JSON como `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` para o endpoint configurado e devolve a resposta do modelo.  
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

`editText` envia o texto do parágrafo ao modelo de IA e devolve o conteúdo revisado como uma string simples.

> **Por que isso funciona:** O LLM vê o parágrafo original e a instrução, então responde com o texto revisado.

## Substituir o conteúdo original do parágrafo

Agora **substituímos o texto do parágrafo** dentro do modelo de objeto Word. Limpamos quaisquer execuções existentes (as peças de texto de baixo nível) e inserimos um novo `Run` contendo a string gerada pela IA.

**Resposta direta:** Remova todos os objetos `Run` existentes do parágrafo e, em seguida, adicione um novo `Run` que contém o texto gerado pela IA, preservando o estilo do parágrafo.

`Run` representa uma sequência contígua de caracteres com a mesma formatação. Ao criar um novo `Run` dentro do `Paragraph` existente, você mantém o estilo original enquanto troca o texto.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` é um segmento de texto com formatação uniforme dentro de um parágrafo.

Tenha cuidado para não chamar `firstParagraph.setText()` — esse método removeria toda a formatação. Usar `Run` preserva o estilo do parágrafo (cabeçalho, marcadores, etc.) enquanto troca os caracteres reais.

## Salvar o documento editado

Por fim, gravamos o documento modificado de volta ao disco. Você pode sobrescrever o arquivo original ou, como fazemos aqui, criar uma cópia nova.

**Resposta direta:** Invocar `document.save("output.docx")` para gravar as alterações; Aspose.Words cuida de todas as conversões de formato automaticamente.

`Document.save` determina o formato de saída a partir da extensão do arquivo, então passar “output.docx” grava um arquivo Word.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` grava o documento em memória em um arquivo no formato especificado.

Ao abrir `output.docx` você deverá ver o primeiro parágrafo agora soando consideravelmente mais formal. Se o LLM não seguiu a instrução perfeitamente, ajuste o prompt ou experimente outra versão de modelo.

## Exemplo completo em funcionamento

Abaixo está o programa completo — copie para `LlmDemo.java`, ajuste os caminhos e execute com `javac` + `java`.

**Resposta direta:** O exemplo completo reúne configuração de endpoint, carregamento de documento, inicialização do modelo de IA, edição de texto e salvamento — tudo em um único método `main`.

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

**Saída esperada:** Abra `output.docx` e você verá o parágrafo original transformado. Por exemplo, uma frase casual como “We’ll get the thing done soon.” pode se tornar “We shall complete the task promptly.” A redação exata depende do modelo que você está usando.

## Perguntas comuns & casos de borda

### E se meu documento tiver várias seções?

O código acima toca apenas o *primeiro* parágrafo da *primeira* seção. Para **edit paragraph with AI** em todo o arquivo, itere sobre `document.getSections()` e depois sobre cada `section.getBody().getParagraphs()`. Lembre‑se de pular parágrafos vazios, caso contrário o LLM receberá uma string vazia e não retornará nada.

### Como lidar com parágrafos grandes que excedem limites de tokens?

A maioria dos LLMs limita a entrada a cerca de 4 000 tokens. Se um parágrafo for excepcionalmente longo, divida‑o em blocos menores antes de chamar `editText`. Você pode reutilizar a mesma instância `AiModel`; apenas fique atento aos limites de taxa do seu servidor local. Dividir garante que cada requisição permaneça dentro da janela de tokens do modelo e evita erros de truncamento.

### Posso usar outra instrução, como “summarize” ou “translate to French”?

Com certeza. O segundo argumento de `editText` é livre. Para um resumo, você pode passar `"Summarize in one sentence"`. Para tradução, `"Translate to French, keep the tone formal"` funciona igualmente bem. Essa flexibilidade permite **replace paragraph text** em diversos cenários sem mudar código.

### E se meu servidor LLM exigir HTTPS com certificado auto‑assinado?

`AiModelEndpoint` aceita URLs com `https://`. Se o certificado não for confiável, será necessário configurar o contexto SSL do Java para aceitá‑lo, ou executar o servidor com um certificado válido. Essa configuração está fora do escopo deste tutorial, mas bem documentada nos guias de SSL para Java.

## Dicas para integração pronta para produção

| Dica | Por que importa |
|-----|----------------|
| **Cachear o endpoint** | Recriar `AiModelEndpoint` a cada requisição adiciona overhead. |
| **Edições em lote** | Se houver muitos parágrafos, envie‑os em uma única requisição (por exemplo, array JSON) para reduzir latência. |
| **Validar saída do LLM** | Sempre verifique se a string retornada não é nula ou vazia antes de inseri‑la. |
| **Logar prompts e respostas** | Útil para depuração e conformidade ao reescrever textos legais. |
| **Fallback elegante** | Se o LLM estiver indisponível, volte ao parágrafo original ou use uma reescrita heurística simples. |

## Perguntas frequentes

**P: Posso usar esta abordagem com um LLM hospedado na nuvem, como Azure OpenAI?**  
Sim. Substitua a URL do endpoint pelo endpoint Azure OpenAI e forneça a chave da API Azure em `AiModelEndpoint`. O restante do código — incluindo inicialização do modelo, chamadas `editText` e manipulação do documento — permanece inalterado, permitindo trocar entre serviços locais e de nuvem com esforço mínimo.

**P: É necessária licença comercial para Aspose.Words?**  
Uma licença válida do Aspose.Words é necessária para implantações em produção; sem ela você verá marcas d'água de avaliação e funcionalidade limitada. Para desenvolvimento e testes, pode usar a licença de avaliação gratuita, que oferece acesso total a recursos por um período limitado.

**P: Como o desempenho escala com documentos grandes?**  
Como editamos um parágrafo por vez e carregamos o documento apenas uma vez, o uso de memória permanece baixo mesmo para arquivos de 500 páginas. O fator dominante é a latência de cada requisição ao LLM, portanto processar em lote ou usar um modelo local mais rápido pode melhorar significativamente o throughput geral.

**P: E se o LLM retornar markup ou HTML?**  
O método `editText` devolve texto simples. Se seu modelo estiver configurado para gerar HTML, será necessário remover as tags (por exemplo, com Jsoup) antes de inserir a string no `Run`. Isso garante que o documento Word permaneça limpo e sem marcação indesejada.

**P: Posso direcionar outros formatos de arquivo, como PDF?**  
Sim. Aspose.Words pode carregar PDF como documento, mas a edição direta de texto em PDF é limitada; converter para DOCX primeiro produz os melhores resultados. Após a edição, você pode salvar novamente em PDF usando `document.save("output.pdf")`.

## Conclusão

Mostramos como **create custom AI model** com Aspose.Words, conectá‑lo a um endpoint compatível com OpenAI e então **edit paragraph with AI** para **make text more formal**. Seguindo os seis passos — definir o endpoint, carregar o documento, inicializar o modelo, recuperar e reescrever o parágrafo, substituir o conteúdo original e salvar o arquivo — você agora possui um padrão reutilizável para processamento de Word impulsionado por IA em Java. Expanda esse padrão para processamento em lote, tradução multilíngue ou revisão automática de contratos, e desbloqueie automação poderosa de documentos sem jamais sair do seu código Java.

---

**Última atualização:** 2026-12-22  
**Testado com:** Aspose.Words for Java 23.9  
**Autor:** Aspose

## Tutoriais relacionados

- [Create Word Document Java With Custom Llm Grammar Check](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Integrate AI with Aspose.Words for Java API to Automate DOCX and PDF Document Processing – AI & ML](/words/java/ai-machine-learning-integration/)
- [Java Aspose Words Text Processing](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}