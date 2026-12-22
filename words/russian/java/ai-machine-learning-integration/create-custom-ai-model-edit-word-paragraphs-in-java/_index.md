---
category: general
date: 2026-12-22
description: Узнайте, как создать пользовательскую AI‑модель на Java с помощью Aspose.Words,
  интегрировать локальную LLM и редактировать абзацы Word, делая текст более формальным
  или заменяя текст абзаца.
draft: false
keywords:
- create custom ai model
- integrate local llm
- how to edit paragraph
- how to make text formal
- rewrite word paragraph
- replace paragraph text
lastmod: 2026-12-22
og_description: Узнайте, как создать пользовательскую AI‑модель на Java с помощью
  Aspose.Words, интегрировать локальную LLM и редактировать абзацы Word, делая текст
  более формальным или заменяя текст абзаца.
og_image_alt: Diagram showing Java code editing a Word paragraph with a custom AI
  model
og_title: Создать пользовательскую AI‑модель для редактирования абзацев Word в Java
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
title: Создать пользовательскую AI‑модель для редактирования абзацев Word в Java
url: /ru/java/ai-machine-learning-integration/create-custom-ai-model-edit-word-paragraphs-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Создать пользовательскую AI‑модель — редактировать абзацы Word на Java

Когда‑нибудь вам нужно было **create custom AI model**, который может отшлифовать абзац в файле Word? Возможно, у вас есть набор контрактов, звучащих слишком неформально, и вы хотите сделать текст более формальным одной строкой кода. Хорошая новость — вы можете сделать именно это без внешних сервисов, без тяжёлых SDK, только Aspose.Words for Java и совместимый с OpenAI endpoint.

В этом руководстве мы пройдём каждый шаг, необходимый для **create custom AI model**, подключим его к локальному серверу LLM и затем используем для *replace paragraph text* более формальной версией. К концу вы получите исполняемую Java‑программу, которая **edit paragraph with AI**, переписывает абзац Word и сохраняет результат на диск. Без лишних деталей, только практическое решение, которое вы можете скопировать‑вставить в свой проект.

> **What you’ll need**  
> • Java 17 или новее (код компилируется и в более ранних версиях, но 17 — оптимальный вариант)  
> • Aspose.Words for Java 23.9 (или последняя версия)  
> • Запущенный совместимый с OpenAI сервер LLM (например, Ollama, LocalAI), прослушивающий `http://localhost:8000/v1`  
> • Входной документ Word (`input.docx`), размещённый в папке, которой вы управляете  

Если вы задаётесь вопросом *why bother building a custom model* вместо прямого вызова OpenAI, ответ — гибкость: вы контролируете endpoint, можете менять модели без изменения кода и держите любые API‑ключи вне репозитория исходного кода. Давайте погрузимся.

## Краткие ответы
- **Can I use a local LLM?** Да, просто укажите `AiModelEndpoint` на `http://localhost:8000/v1`.  
- **Do I need an internet connection?** Нет, локальный сервер работает офлайн после запуска.  
- **Which Aspose.Words version is required?** Версия 23.9 или новее.  
- **Will formatting be preserved?** Стиль абзаца сохраняется, потому что мы заменяем только текстовые run‑ы.  
- **How long does the demo take?** Менее минуты для типичного абзаца из 200 слов на современном ноутбуке.

## Что такое create custom AI model?
`create custom AI model` относится к настройке Aspose.Words для вызова внешней, совместимой с OpenAI языковой модели, которую вы размещаете самостоятельно. Это позволяет выполнять AI‑управляемые правки без отправки данных в сторонний облачный сервис, предоставляя полный контроль над конфиденциальностью, задержкой и версионированием модели, при этом интеграция остаётся простой.

## Почему использовать локальный LLM для редактирования абзацев Word?
Использование локального LLM даёт вам полный контроль над конфиденциальностью данных, задержкой и версионированием модели. Aspose.Words может работать с любым endpoint, соответствующим схеме чата OpenAI, поэтому вы можете переключиться с Ollama на Azure OpenAI, изменив лишь один URL и API‑ключ.

## Create custom AI model – настройка и конфигурация
Сначала нам нужно указать Aspose.Words, где находится наш LLM. Класс `AiModelEndpoint` хранит URL и необязательный API‑ключ. Поскольку мы используем локальный сервер, ключ может быть пустой строкой, но параметр обязателен.

**Direct answer:** Определите `AiModelEndpoint` с URL локального сервера и пустым API‑ключом; этот объект сообщает Aspose.Words, куда отправлять все AI‑запросы.

`AiModelEndpoint` — простой контейнер, который хранит адрес endpoint и токен аутентификации для AI‑сервиса.  
```java
import com.aspose.words.ai.*;

public class LlmDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Define the LLM endpoint (OpenAI‑compatible)
        AiModelEndpoint llmEndpoint = new AiModelEndpoint(
                "http://localhost:8000/v1",   // URL of your LLM server
                "my-api-key");                // API key if required
```

**Pro tip:** Если вы когда‑нибудь переключитесь на размещённую модель (например, Azure OpenAI), просто измените URL и ключ — другие изменения кода не требуются.

## Загрузить документ Word
Теперь мы загружаем исходный файл в память. `Document` может читать `.docx`, `.doc`, `.rtf` и многие другие форматы, но в этом примере мы используем `.docx`.

**Direct answer:** Создайте объект `Document`, указав путь к `input.docx`; Aspose.Words загружает файл в управляемую объектную модель.

`Document` — верхний объект Aspose.Words, представляющий один файл Word в памяти.  
```java
        // Step 2: Load the source Word document
        Document document = new Document("YOUR_DIRECTORY/input.docx");
```

Убедитесь, что `YOUR_DIRECTORY` указывает на реальную папку; иначе вы получите `FileNotFoundException`. В реальном приложении путь можно передать как аргумент командной строки или считать из конфигурационного файла.

## Инициализировать пользовательскую AI‑модель
Мы создаём `AiModel` типа `CUSTOM` и передаём ему endpoint, определённый ранее. Это указывает Aspose.Words направлять все AI‑вызовы через наш собственный сервер.

**Direct answer:** Создайте `AiModel` с `AiModelType.CUSTOM` и ранее созданным `AiModelEndpoint`; Aspose.Words будет использовать эту модель для каждого вызова `editText`.

`AiModel` инкапсулирует тип модели, endpoint и необязательное имя модели, позволяя Aspose.Words генерировать корректный JSON‑payload для LLM.  
```java
        // Step 3: Create a custom AI model that uses the endpoint
        AiModel llmModel = new AiModel(AiModelType.CUSTOM, llmEndpoint);
```

`AiModel` представляет конфигурацию AI‑модели, которую Aspose.Words использует при взаимодействии с языковым сервисом.

## Получить и переписать первый абзац
Здесь мы действительно **make text more formal**. Мы получаем первый абзац, отправляем его исходный текст модели с подсказкой и получаем отредактированную версию.

**Direct answer:** Вызовите `editText` для текста первого абзаца с подсказкой «Make it more formal»; метод вернёт исправленную строку от LLM.

`editText` отправляет JSON‑payload вида `{ "model": "...", "messages": [{ "role":"user", "content":"<text>\nMake it more formal"}] }` на настроенный endpoint и возвращает ответ модели.  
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

`editText` отправляет текст абзаца в AI‑модель и возвращает отредактированное содержимое как обычную строку.

**Why this works:** LLM видит оригинальный абзац и инструкцию, затем отвечает отредактированным текстом.

## Заменить оригинальное содержимое абзаца
Теперь мы **replace paragraph text** в объектной модели Word. Мы удаляем все существующие run‑ы (низкоуровневые фрагменты текста) и вставляем новый `Run`, содержащий строку, сгенерированную AI.

**Direct answer:** Удалите все существующие объекты `Run` из абзаца, затем добавьте новый `Run`, содержащий AI‑сгенерированный текст, сохраняя стиль абзаца.

`Run` представляет собой непрерывный набор символов с одинаковым форматированием. Создавая новый `Run` внутри существующего `Paragraph`, вы сохраняете оригинальный стиль, заменяя только текст.  
```java
        // Step 5: Replace the original paragraph content with the rewritten text
        firstParagraph.removeAllChildren();
        firstParagraph.appendChild(new Run(document, rewrittenText));
```

`Run` — сегмент текста с единообразным форматированием внутри абзаца.

Будьте осторожны, не вызывайте `firstParagraph.setText()` — этот метод удалит всё форматирование. Использование `Run` сохраняет стиль абзаца (заголовок, маркер и т.д.), заменяя только сами символы.

## Сохранить отредактированный документ
Наконец, мы записываем изменённый документ обратно на диск. Вы можете перезаписать оригинальный файл или, как в нашем случае, создать новую копию.

**Direct answer:** Вызовите `document.save("output.docx")`, чтобы записать изменения; Aspose.Words автоматически обрабатывает все конвертации форматов.

`Document.save` определяет формат вывода по расширению файла, поэтому передача «output.docx» сохраняет документ Word.  
```java
        // Step 6: Save the edited document
        document.save("YOUR_DIRECTORY/output.docx");
    }
}
```

`Document.save` записывает документ из памяти в файл в указанном формате.

Когда вы откроете `output.docx`, первый абзац будет звучать значительно более формально. Если LLM не выполнил инструкцию точно, вы можете скорректировать подсказку или попробовать другую версию модели.

## Полный рабочий пример
Ниже приведена полная программа — скопируйте её в `LlmDemo.java`, скорректируйте пути и запустите с помощью `javac` + `java`.

**Direct answer:** Полный пример объединяет конфигурацию endpoint, загрузку документа, инициализацию AI‑модели, редактирование текста и сохранение — всё в едином методе `main`.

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

**Expected output:** Откройте `output.docx`, и вы увидите преобразованный оригинальный абзац. Например, неформальное предложение «We’ll get the thing done soon.» может стать «We shall complete the task promptly.» Точная формулировка зависит от используемой модели.

## Распространённые вопросы и крайние случаи

### Что если мой документ имеет несколько разделов?
Приведённый код изменяет только *first* абзац *first* раздела. Чтобы **edit paragraph with AI** по всему файлу, пройдитесь в цикле по `document.getSections()`, а затем по каждому `section.getBody().getParagraphs()`. Не забудьте пропускать пустые абзацы, иначе LLM получит пустую строку и ничего не вернёт.

### Как обрабатывать большие абзацы, превышающие лимиты токенов?
Большинство LLM ограничивают ввод примерно 4 000 токенами. Если абзац необычно длинный, разбейте его на более мелкие части перед вызовом `editText`. Вы можете переиспользовать тот же экземпляр `AiModel`; просто учитывайте ограничения по частоте запросов на вашем локальном сервере. Разбиение гарантирует, что каждый запрос укладывается в токен‑окно модели и избегает ошибок усечения.

### Могу ли я использовать другую инструкцию, например «summarize» или «translate to French»?
Конечно. Второй аргумент `editText` свободен. Для резюме можно передать `"Summarize in one sentence"`. Для перевода — `"Translate to French, keep the tone formal"`. Такая гибкость позволяет вам **replace paragraph text** в разных сценариях без изменения кода.

### Что если мой сервер LLM требует HTTPS с самоподписанным сертификатом?
`AiModelEndpoint` принимает URL с `https://`. Если сертификат не доверен, вам нужно настроить SSL‑контекст Java, чтобы доверять ему, либо запустить сервер с действительным сертификатом. Эта настройка выходит за рамки данного руководства, но хорошо описана в руководствах по Java SSL.

## Советы для интеграции в продакшн
| Совет | Почему это важно |
|-----|----------------|
| **Cache the endpoint** | Повторное создание `AiModelEndpoint` для каждого запроса добавляет накладные расходы. |
| **Batch edits** | Если у вас много абзацев, отправляйте их одним запросом (например, JSON‑массив), чтобы снизить задержку. |
| **Validate LLM output** | Всегда проверяйте возвращённую строку на `null` или пустое значение перед вставкой. |
| **Log prompts and responses** | Полезно для отладки и соответствия требованиям, когда вы переписываете юридический текст. |
| **Graceful fallback** | Если LLM недоступен, используйте оригинальный абзац или простую эвристическую правку. |

## Часто задаваемые вопросы

**Q: Можно ли использовать этот подход с облачной LLM, такой как Azure OpenAI?**  
Да. Замените URL endpoint на Azure OpenAI endpoint и укажите Azure API‑ключ в `AiModelEndpoint`. Остальной код — включая инициализацию модели, вызовы `editText` и работу с документом — остаётся без изменений, поэтому переключаться между локальными и облачными сервисами можно с минимальными усилиями.

**Q: Требуется ли коммерческая лицензия для Aspose.Words?**  
Для продакшн‑развёртываний необходима действующая лицензия Aspose.Words; без неё вы увидите водяные знаки оценки и ограниченный функционал. Для разработки и тестирования можно использовать бесплатную оценочную лицензию, предоставляющую полный доступ к функциям на ограниченный период.

**Q: Как масштабируется производительность при работе с большими документами?**  
Поскольку мы редактируем один абзац за раз и загружаем документ только один раз, использование памяти остаётся низким даже для файлов в 500 страниц. Основным фактором является задержка каждого запроса к LLM, поэтому пакетная обработка или более быстрая локальная модель могут существенно повысить общую пропускную способность.

**Q: Что если LLM возвращает разметку или HTML?**  
Метод `editText` возвращает обычный текст. Если ваша модель настроена выводить HTML, вам потребуется удалить теги (например, с помощью Jsoup) перед вставкой строки в `Run`. Это гарантирует, что документ Word останется чистым и без нежелательной разметки.

**Q: Можно ли работать с другими форматами файлов, например PDF?**  
Да. Aspose.Words может загрузить PDF как документ, но прямое редактирование текста PDF ограничено; конвертация в DOCX сначала даёт наилучшие результаты. После редактирования вы можете сохранить документ обратно в PDF с помощью `document.save("output.pdf")`.

## Заключение
Мы показали, как **create custom AI model** с помощью Aspose.Words, подключить её к совместимому с OpenAI endpoint и затем **edit paragraph with AI**, чтобы **make text more formal**. Следуя шести шагам — определить endpoint, загрузить документ, инициализировать модель, получить и переписать абзац, заменить оригинальное содержимое и сохранить файл — вы получаете переиспользуемый шаблон для AI‑управляемой обработки Word в Java. Расширьте этот шаблон для пакетной обработки, многократного перевода или автоматической проверки контрактов, и вы откроете мощную автоматизацию документов, не покидая свою Java‑базу кода.

---

**Последнее обновление:** 2026-12-22  
**Тестировано с:** Aspose.Words for Java 23.9  
**Автор:** Aspose

## Связанные руководства
- [Создать документ Word на Java с пользовательской проверкой грамматики LLM](/words/java/ai-machine-learning-integration/create-word-document-java-with-custom-llm-grammar-check/)
- [Интегрировать AI с Aspose.Words for Java API для автоматизации обработки DOCX и PDF документов – AI & ML](/words/java/ai-machine-learning-integration/)
- [Обработка текста Aspose Words на Java](/words/java/ai-machine-learning-integration/java-aspose-words-text-processing/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}