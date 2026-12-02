---
category: general
date: 2026-12-01
description: Создайте пустой документ Word в Python, затем изучите, как добавить тень
  к фигуре, применить эффект тени и изменить её непрозрачность для отполированных
  документов.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: ru
lastmod: 2026-12-01
og_description: Создайте пустой документ Word в Python, затем добавьте тень к фигуре,
  примените эффект тени и измените непрозрачность тени для полированных документов.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Создать пустой документ Word и добавить тень к фигуре в Python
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
title: Создать пустой документ Word и добавить тень к фигуре в Python
url: /ru/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать пустой документ Word и добавить тень к фигуре в Python

Если вам нужно **создать пустой документ Word** с помощью Aspose.Words for Python, это руководство покажет точные шаги. Вы также узнаете, **как добавить тень** к фигуре, **применить эффект тени** и **изменить непрозрачность тени** для профессионального вида.

Пустой документ — это холст для любой задачи автоматизации Word. К концу этого урока вы сможете сгенерировать пустой `.docx`, вставить фигуру и настроить её тень — всё это несколькими строками кода на Python.

## Что понадобится

Прежде чем начать, убедитесь, что у вас есть:

* Python 3.8 или новее.
* Пакет `aspose-words` (`pip install aspose-words`).
* Базовые знания программирования на Python.
* IDE или текстовый редактор по вашему выбору.

Эти предварительные условия гарантируют, что код будет работать без дополнительной настройки.

## Создание пустого документа Word – начальная настройка

Первый шаг — создать пустой объект `Document`. Этот объект представляет полностью пустой файл Word, который вы позже сможете заполнить содержимым.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` создаёт в‑памяти представление файла `.docx` без абзацев, таблиц или фигур. Начало с чистого листа гарантирует, что всё форматирование будет полностью под вашим контролем.

## Добавление фигуры в документ

Тень может быть применена только к графическому объекту. Здесь мы вставляем простую прямоугольную фигуру на первую страницу.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder` предоставляет удобный API для вставки объектов. Фигура становится первым дочерним узлом дерева документа, что необходимо для следующего шага, где мы получаем эту фигуру.

## Как добавить тень к фигуре

Теперь мы находим только что добавленную фигуру и включаем её тень. Объект `ShadowFormat` управляет каждым визуальным аспектом тени.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

Установка `visible` в `True` включает тень. Если в документе нет фигур, `get_child` вызовет ошибку; поэтому убедитесь, что фигура существует перед вызовом этого метода (как мы сделали на предыдущем шаге).

## Применение настроек эффекта тени

Внешний вид тени определяется смещением, радиусом размытия и цветом. Регулирование этих значений позволяет имитировать реальное освещение.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` и `offset_y` перемещают тень относительно фигуры.  
* `blur` определяет, насколько размытым будет край тени.  
* `color` позволяет задать любой RGB‑значение; чёрный часто используется по умолчанию.

Эти параметры вместе образуют логику **применения эффекта тени**, необходимую для большинства документов.

## Изменение непрозрачности тени для точной настройки внешнего вида

Непрозрачность контролирует, насколько прозрачной выглядит тень. Значение `0` — полностью прозрачная, `1` — полностью непрозрачная.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

Настраивая `opacity`, вы можете создавать как лёгкие подсказки глубины, так и ярко выраженные драматические тени. Это завершает часть урока, посвящённую **изменению непрозрачности тени**.

## Сохранение документа

После настройки тени запишите документ на диск. Откройте полученный файл в Microsoft Word, чтобы убедиться в правильности эффекта.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

Когда вы откроете *ShadowShape.docx*, вы увидите пустую страницу с прямоугольником, у которого мягкая полупрозрачная тень смещена на 5 pt в обе стороны.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Результат создания пустого документа Word с фигурой, содержащей эффект тени"}

*Изображение выше показывает окончательный результат: прямоугольная фигура с видимой применённой тенью.*

## Полный исполняемый пример

Объединив все шаги, вы получаете автономный скрипт, который можно сразу запустить.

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

**Ожидаемый результат:** Файл с именем *ShadowShape.docx*, содержащий одну страницу с прямоугольником, отбрасывающим 50 % непрозрачную, размытую тень, смещённую на 5 pt.

## Распространённые подводные камни и рекомендации по лучшим практикам

* **Наличие фигуры:** Всегда добавляйте фигуру перед тем, как обращаться к её `shadow_format`. Попытка получить несуществующую фигуру вызывает `ValueError`.  
* **Единицы измерения:** Смещения и размытие измеряются в пунктах (1 pt = 1/72 in). Подбирайте эти числа в зависимости от макета конечного документа.  
* **Производительность:** Включение теней для большого количества фигур может увеличить размер файла. Используйте их умеренно для заголовков или выделяющих графических элементов.  
* **Согласованность цветов:** Если ваш документ использует корпоративную палитру, задайте `shadow.color`, соответствующий этой палитре, для единого визуального стиля.

## Заключение

Теперь вы знаете, как **создать пустой документ Word** в Python, **добавить тень к фигуре**, **применить эффект тени** и **изменить непрозрачность тени**, чтобы получить отшлифованный визуальный стиль. Полный пример демонстрирует минимальный, но функциональный рабочий процесс, который можно расширять для более сложных сценариев, таких как несколько фигур, градиентные тени или динамическая непрозрачность в зависимости от ввода пользователя.

### Что дальше?

* Исследуйте **добавление тени к фигуре** с различными значениями `ShapeType` (например, `ELLIPSE`, `CLOUD`).  
* Сочетайте тени с другими параметрами форматирования, такими как фаски или отражения.  
* Автоматизируйте массовую обработку существующих документов, чтобы добавить согласованное стилизование теней по всему набору отчётов.

Экспериментируйте с параметрами и интегрируйте эту технику в свои конвейеры генерации документов. Приятного кодинга!

## Что вам следует изучить дальше?

Следующие руководства охватывают тесно связанные темы, которые развивают техники, продемонстрированные в этом руководстве. Каждый ресурс включает полностью работающие примеры кода с пошаговыми объяснениями, помогая вам освоить дополнительные возможности API и исследовать альтернативные подходы в собственных проектах.

- [Создать пустой документ Word и добавить тень к фигуре – Полное руководство на Python](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [Как добавить тень к фигуре Word с помощью Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Добавить тень к фигуре в Word с Python – Полное руководство](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}