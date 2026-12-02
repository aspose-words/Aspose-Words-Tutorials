---
category: general
date: 2026-12-01
description: Insira um botão de comando em um documento com ActiveX. Aprenda como
  adicionar um botão interativo, definir o texto do botão e inserir o controle ActiveX
  em poucos passos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: pt
lastmod: 2026-12-01
og_description: Inserir botão de comando usando controles ActiveX. Este guia mostra
  como adicionar um botão interativo, definir o texto do botão e adicionar o controle
  ActiveX rapidamente.
og_image_alt: Diagram of a document with an inserted command button
og_title: Inserir botão de comando com ActiveX – guia passo a passo
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Insert command button into a document with ActiveX. Learn how to add
    interactive button, set button text, and add activex control in a few steps.
  headline: Insert command button into a document using ActiveX controls
  type: TechArticle
tags:
- ActiveX
- OLE
- UI controls
- document automation
title: Inserir botão de comando em um documento usando controles ActiveX
url: /pt/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Inserir botão de comando em um documento usando controles ActiveX

Se você precisar **inserir botão de comando** em um documento, este tutorial mostra o processo completo. Você verá como adicionar um botão interativo, definir sua legenda e incorporar o controle ActiveX com apenas algumas linhas de código.

Muitos desenvolvedores se perguntam **como adicionar botão** objetos a um layout estilo Word sem abrir a interface completa. Ao final deste guia você terá um trecho reutilizável que funciona com qualquer biblioteca construtora compatível com OLE, e entenderá as armadilhas de dimensionamento, posicionamento e manipulação de legendas.

## Pré-requisitos

* Um projeto .NET direcionado ao .NET 6 ou posterior (o código também funciona no .NET Framework 4.8).  
* Uma referência à biblioteca de construção de documentos que expõe `builder.insertForms2OleControl`.  
* Familiaridade básica com C# e conceitos OLE/ActiveX.

Nenhum pacote NuGet adicional é necessário além da própria biblioteca construtora.

## Inserir botão de comando com o construtor de documentos

O primeiro passo é chamar o método `insertForms2OleControl` do construtor. Este método cria um controle OLE do tipo **CommandButton** e retorna uma instância `Forms2OleControl` que você pode configurar ainda mais.

```csharp
using System;
using MyDocBuilder;   // Replace with the actual namespace of your builder library

class Program
{
    static void Main()
    {
        // Create a new document builder (adjust the constructor to your library)
        var builder = new DocumentBuilder();

        // Insert a CommandButton OLE control into the document.
        // Parameters: progId, width (pt), height (pt), left (pt), top (pt)
        Forms2OleControl commandButton = builder.InsertForms2OleControl(
            progId: "CommandButton",   // ProgID of the ActiveX control
            width: 150,                // Width in points
            height: 50,                // Height in points
            left: 200,                 // Left position in points
            top: 100);                 // Top position in points

        // The control is now part of the document; you can manipulate it further.
        Console.WriteLine("Command button inserted successfully.");
    }
}
```

**Por que isso funciona:**  
`InsertForms2OleControl` registra o controle como um objeto OLE, que o documento host trata como qualquer outro elemento incorporado. O método retorna um wrapper fortemente tipado (`Forms2OleControl`) que expõe propriedades como `Caption`, `Enabled` e ganchos de eventos.

## Adicionar botão interativo ao layout

Depois que o controle existir no documento, você pode querer torná‑lo visualmente distinto ou anexar comportamento de UI adicional. O construtor normalmente fornece métodos para definir propriedades diretamente no objeto retornado.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Dica profissional:** Quando você planeja distribuir o documento para usuários que podem ter diferentes configurações de DPI de tela, prefira unidades em pontos (conforme mostrado) em vez de valores em pixels. Isso garante que o botão seja dimensionado corretamente em todos os dispositivos.

## Definir texto do botão (legenda)

Um dos requisitos mais comuns é **definir o texto do botão** para que os usuários saibam o que o controle faz. A propriedade `Caption` controla o rótulo visível no CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Se mais tarde você precisar mudar a legenda com base em condições de tempo de execução, basta atribuir uma nova string a `Caption`. A alteração é persistida no fluxo OLE, de modo que o documento reflita o novo texto na próxima vez que for aberto.

## Adicionar controle ActiveX – considerações finais

Ao **adicionar controle activex** objetos, tenha em mente o seguinte:

| Consideração                | Recomendação                                            |
|------------------------------|-----------------------------------------------------------|
| Configurações de segurança            | Garanta que a aplicação host confie no controle ActiveX.   |
| Compatibilidade                | Teste na versão mais antiga do Office que você pretende suportar. |
| Manipulação de eventos               | A maioria dos construtores permite vincular eventos VBA ou .NET após a inserção. |
| Serialização                | Salve o documento após cada modificação para evitar perda de dados. |

Abaixo está uma versão compacta que combina todas as etapas em um único método que você pode reutilizar em todo o seu projeto:

```csharp
public static Forms2OleControl InsertCommandButton(
    DocumentBuilder builder,
    double left = 200,
    double top = 100,
    double width = 150,
    double height = 50,
    string caption = "Click Me")
{
    // Insert the ActiveX CommandButton
    var btn = builder.InsertForms2OleControl(
        progId: "CommandButton",
        width: width,
        height: height,
        left: left,
        top: top);

    // Configure basic properties
    btn.Enabled = true;
    btn.Caption = caption;
    btn.ToolTip = $"Button at ({left},{top})";

    return btn;
}
```

**Como adicionar botão** usando o auxiliar:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Executar o programa cria um documento que contém um CommandButton totalmente funcional pronto para a interação do usuário.

## Saída esperada

Ao abrir o documento gerado em um host compatível (por exemplo, Microsoft Word), você deverá ver:

* Um botão retangular posicionado a 200 pt da borda esquerda e 100 pt da borda superior.  
* O tamanho do botão é 150 pt × 50 pt.  
* O rótulo exibe **Click Me** (ou qualquer legenda que você forneceu).  

Clicar no botão acionará sua ação padrão (geralmente um placeholder de macro) a menos que você anexe código de evento personalizado.

## Armadilhas comuns e como evitá‑las

| Sintoma                              | Causa                              | Correção |
|--------------------------------------|------------------------------------|----------|
| O botão aparece como uma caixa vazia       | Aplicação host bloqueia ActiveX   | Ajuste as configurações de segurança ou assine o controle. |
| A legenda não é exibida                | Propriedade errada (`Text` vs `Caption`) | Use `Caption` para controles CommandButton. |
| O botão está desalinhado                  | Mistura de unidades pixel e ponto       | Mantenha pontos; o construtor espera pontos. |

## Próximos passos

* **Adicionar ações de botão interativo** vinculando o controle a uma macro VBA ou a um manipulador de eventos .NET.  
* Explore outros controles ActiveX (por exemplo, `CheckBox`, `ComboBox`) usando o mesmo padrão `InsertForms2OleControl`.  
* Se você precisar **adicionar botão interativo** em várias páginas, encapsule a lógica de inserção em uma classe utilitária como mostrado acima.

---

### Conclusão

Agora você sabe como **inserir botão de comando** em um documento, **adicionar recursos de botão interativo**, **definir o texto do botão** e adicionar corretamente **controle activex** usando um trecho simples de C#. Experimente diferentes tamanhos, legendas e ligações de eventos para adaptar o botão ao fluxo de trabalho da sua aplicação.

Feliz codificação, e sinta‑se à vontade para compartilhar suas variações nos comentários!

## O que você deve aprender a seguir?

Os tutoriais a seguir cobrem tópicos intimamente relacionados que se baseiam nas técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens de implementação alternativas em seus próprios projetos.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}