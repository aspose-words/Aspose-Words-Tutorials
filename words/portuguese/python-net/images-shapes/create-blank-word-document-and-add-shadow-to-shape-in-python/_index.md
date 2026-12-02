---
category: general
date: 2026-12-01
description: Crie um documento Word em branco em Python, depois aprenda como adicionar
  sombra a uma forma, aplicar efeito de sombra e alterar a opacidade da sombra para
  documentos refinados.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: pt
lastmod: 2026-12-01
og_description: Crie um documento Word em branco em Python, depois adicione sombra
  a uma forma, aplique o efeito de sombra e altere a opacidade da sombra para documentos
  refinados.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Criar documento Word em branco e adicionar sombra a forma em Python
schemas:
- author: Aspose
  dateModified: '2026-12-01'
  description: Create blank word document in Python, then learn how to add shadow
    to a shape, apply shadow effect, and change shadow opacity for polished documents.
  headline: Create blank word document and add shadow to shape in Python
  type: TechArticle
tags:
- Aspose.Words
- Python
- Word automation
- Shadow effect
title: Criar documento Word em branco e adicionar sombra à forma em Python
url: /pt/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Crie um documento Word em branco e adicione sombra a uma forma em Python

Se você precisa **criar um documento Word em branco** com Aspose.Words para Python, este guia mostra os passos exatos. Você também descobrirá **como adicionar sombra** a uma forma, **aplicar efeito de sombra** e **alterar a opacidade da sombra** para um visual profissional.

Um documento em branco é a tela para toda tarefa de automação do Word. Ao final deste tutorial você será capaz de gerar um `.docx` vazio, inserir uma forma e personalizar a aparência da sombra — tudo com poucas linhas de código Python.

## O que você precisará

Antes de começar, certifique‑se de que você tem:

* Python 3.8 ou mais recente.
* O pacote `aspose-words` (`pip install aspose-words`).
* Familiaridade básica com programação em Python.
* Uma IDE ou editor de texto de sua preferência.

Esses pré‑requisitos garantem que o código seja executado sem configurações adicionais.

## Crie um documento Word em branco – configuração inicial

O primeiro passo é instanciar um objeto `Document` vazio. Esse objeto representa um arquivo Word completamente em branco que você pode preencher posteriormente com conteúdo.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` cria uma representação em memória de um arquivo `.docx` sem parágrafos, tabelas ou formas. Começar a partir de uma tela limpa garante que toda formatação adicionada esteja totalmente sob seu controle.

## Adicione uma forma ao documento

Uma sombra só pode ser aplicada a um objeto de desenho. Aqui inserimos uma forma retangular simples na primeira página.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` fornece uma API conveniente para inserção de objetos. A forma torna‑se o primeiro filho da árvore de nós do documento, o que é necessário para a próxima etapa que recupera a forma.

## Como adicionar sombra a uma forma

Agora localizamos a forma que acabamos de inserir e habilitamos sua sombra. O objeto `ShadowFormat` controla cada aspecto visual da sombra.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Definir `visible` como `True` liga a sombra. Se o documento não contiver formas, `get_child` geraria um erro; portanto, assegure‑se de que uma forma exista antes de chamar este método (como fizemos na etapa anterior).

## Aplicar configurações de efeito de sombra

A aparência de uma sombra é definida por deslocamento, raio de desfoque e cor. Ajustar esses valores permite imitar iluminação do mundo real.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` e `offset_y` movem a sombra em relação à forma.
* `blur` determina o quão difusa a borda da sombra aparece.
* `color` permite escolher qualquer valor RGB; preto é um padrão comum.

Esses parâmetros juntos constituem a lógica de **aplicar efeito de sombra** que você precisa na maioria dos documentos.

## Alterar a opacidade da sombra para um visual refinado

A opacidade controla quão transparente a sombra parece. Um valor de `0` é totalmente transparente, enquanto `1` é completamente opaco.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Ao ajustar `opacity`, você pode criar sutis indicações de profundidade ou sombras ousadas e dramáticas. Isso completa a parte de **alterar a opacidade da sombra** do tutorial.

## Salve o documento

Depois de configurar a sombra, grave o documento no disco. Você pode abrir o arquivo resultante no Microsoft Word para verificar o efeito.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Ao abrir *ShadowShape.docx*, você verá uma página em branco contendo um retângulo com uma sombra suave, semitransparente, deslocada em 5 pt em ambas as direções.

![Resultado da criação de documento Word em branco com uma forma apresentando efeito de sombra](https://example.com/placeholder-image.png){: .center-image alt="Resultado da criação de documento Word em branco com uma forma apresentando efeito de sombra"}

*A imagem acima mostra o resultado final: uma forma retangular com sombra visível aplicada.*

## Exemplo completo executável

Juntando todas as etapas, você obtém um script autocontido que pode ser executado imediatamente.

```python
import aspose.words as aw

def create_document_with_shadow(output_path: str):
    # Create a blank document
    doc = aw.Document()

    # Insert a rectangle shape
    builder = aw.DocumentBuilder(doc)
    builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)

    # Retrieve the shape and enable shadow
    shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
    shadow = shape.shadow_format
    shadow.visible = True

    # Configure shadow appearance
    shadow.offset_x = 5
    shadow.offset_y = 5
    shadow.blur = 3
    shadow.color = aw.drawing.Color.black

    # Change shadow opacity
    shadow.opacity = 0.5

    # Save the document
    doc.save(output_path)
    print(f"Document saved to {output_path}")

if __name__ == "__main__":
    create_document_with_shadow("ShadowShape.docx")
```

**Saída esperada:** Um arquivo chamado *ShadowShape.docx* contendo uma única página com um retângulo que projeta uma sombra desfocada, 50 % opaca, deslocada em 5 pt.

## Armadilhas comuns e dicas de boas práticas

* **Existência da forma:** Sempre adicione uma forma antes de tentar acessar seu `shadow_format`. Tentar recuperar uma forma inexistente gera um `ValueError`.
* **Unidades:** Deslocamentos e desfoque são medidos em pontos (1 pt = 1/72 in). Ajuste esses números com base no layout final do documento.
* **Desempenho:** Habilitar sombras em muitas formas pode aumentar o tamanho do arquivo. Use‑as com moderação em títulos ou gráficos de destaque.
* **Consistência de cor:** Se seu documento usa uma paleta de cores corporativa, defina `shadow.color` para combinar com a paleta, garantindo um visual coeso.

## Conclusão

Agora você sabe como **criar um documento Word em branco** em Python, **adicionar sombra a uma forma**, **aplicar efeito de sombra** e **alterar a opacidade da sombra** para alcançar um estilo visual refinado. O exemplo completo demonstra um fluxo de trabalho mínimo, porém funcional, que pode ser expandido para cenários mais complexos, como múltiplas formas, sombras gradientes ou opacidade dinâmica baseada na entrada do usuário.

### O que vem a seguir?

* Explore **adicionar sombra a forma** com diferentes valores de `ShapeType` (por exemplo, `ELLIPSE`, `CLOUD`).
* Combine sombras com outras opções de formatação, como chanfrados ou reflexos.
* Automatize o processamento em lote de documentos existentes para aplicar estilos de sombra consistentes em toda uma suíte de relatórios.

Sinta‑se à vontade para experimentar os parâmetros e integrar esta técnica em seus próprios pipelines de geração de documentos. Boa codificação!

## O que você deve aprender a seguir?

Os tutoriais a seguir abordam tópicos intimamente relacionados que ampliam as técnicas demonstradas neste guia. Cada recurso inclui exemplos de código completos e funcionais, com explicações passo a passo para ajudá‑lo a dominar recursos adicionais da API e explorar abordagens alternativas em seus próprios projetos.

- [Criar documento Word em branco e adicionar sombra a forma – Guia completo em Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Como adicionar sombra a uma forma Word usando Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Adicionar sombra a forma no Word com Python – Guia completo](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}