---
category: general
date: 2026-11-28
description: C#'de ActiveX denetimlerini eklemeyi öğrenin—ActiveX denetimi ekleyin,
  komut düğmesi ekleyin ve belgeyi DOCX olarak kaydedin. Etkileşimli Word dosyaları
  için adım adım rehber.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: tr
lastmod: 2026-11-28
og_description: C#'ta ActiveX denetimlerini nasıl eklenir—ActiveX denetimi ekleyin,
  komut düğmesi ekleyin ve belgeyi DOCX olarak kaydedin. Etkileşimli Word dosyaları
  için bu eksiksiz rehberi izleyin.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: C# ile bir Word belgesine ActiveX denetimleri nasıl eklenir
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
title: C# ile bir Word belgesine ActiveX denetimlerini nasıl eklenir?
url: /tr/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# C# ile bir Word belgesine ActiveX denetimleri ekleme

Microsoft Word dosyasına **ActiveX ekleme** ihtiyacınız varsa, bu rehber tam adımları gösterir. ActiveX denetimi nasıl eklenir, bir komut düğmesi nasıl eklenir ve IDE'den çıkmadan **belgeyi docx olarak kaydet** nasıl yapılır göreceksiniz.

Word belgesine etkileşimli bir düğme eklemek, kullanıcıların makroları veya dış süreçleri doğrudan dosyadan tetiklemeleri gerektiğinde yaygın bir gereksinimdir. Aşağıdaki bölümlerde ihtiyacınız olan her şeyi—ön koşullar, tam kod listesi ve kenar durumlarıyla başa çıkma ipuçları—kapsıyoruz.

## Ön Koşullar

Başlamadan önce şunların yüklü olduğundan emin olun:

* .NET 6.0 veya üzeri (örnek .NET Core ve .NET Framework ile çalışır)
* **Aspose.Words for .NET** lisansı (ücretsiz deneme sürümü değerlendirme için yeterlidir)
* Visual Studio 2022 veya herhangi bir C#‑uyumlu editör
* C# ve Word nesne modeli hakkında temel bilgi

> **Pro ipucu:** Manuel DLL yönetiminden kaçınmak için `dotnet add package Aspose.Words` komutuyla Aspose.Words NuGet paketini kurun.

## Adım 1: Projeyi oluşturun ve ad alanlarını içe aktarın

Yeni bir konsol uygulaması oluşturun ve gerekli `using` yönergelerini ekleyin. Bu adım, Word belgeleriyle çalışmak için ortamı hazırlar.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

`Aspose.Words` ad alanı, **ActiveX denetimi ekle** için kullanacağımız `Document`, `DocumentBuilder` ve `Forms2OleControl` sınıflarını sağlar.

## Adım 2: Boş bir Word belgesi oluşturun

Rehberdeki ilk uygulanabilir satır, yeni ve boş bir belge nesnesi oluşturur. Bu nesne, bellekteki tüm `.docx` dosyasını temsil eder.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Yeni bir `Document` oluşturmak, daha sonra ekleyeceğimiz ActiveX denetimini etkileyebilecek gizli biçimlendirmelerin olmamasını sağlar.

## Adım 3: DocumentBuilder'ı başlatın

`DocumentBuilder`, içerik eklemek için Aspose.Words’un akıcı API’sidir. Başlatılması, oluşturduğumuz belgeye bağlanmasını sağlar.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Bir builder sayesinde imleci konumlandırabilir, paragraflar ekleyebilir ve en önemlisi **etkileşimli düğme ekle** öğelerini oluşturabiliriz.

## Adım 4: ActiveX komut düğmesi ekleyin

Şimdi gerçekten **komut düğmesi ekle**—Word içinde tıklanabilir bir düğme olarak görünen ActiveX denetimi. `InsertForms2OleControl` yöntemi, yapılandırabileceğimiz bir `Forms2OleControl` nesnesi döndürür.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

`Forms2OleControlType.CommandButton` enum değeri, Aspose.Words’a standart bir Windows komut düğmesi oluşturmasını söyler. Farklı bir denetim (ör. onay kutusu) istiyorsanız, enum’u buna göre değiştirin.

### Neden Forms2OleControl Kullanılır?

* **Uyumluluk** – ActiveX denetimleri, Windows üzerindeki Microsoft Word tarafından tam desteklenir.
* **Etkileşim** – Kullanıcılar düğmeye tıklayarak bir makro çalıştırabilir, bir URL açabilir veya bir COM nesnesi yürütebilir.
* **Taşınabilirlik** – Denetim, `.docx` paketinin içinde saklanır; böylece dosya tek, bağımsız bir belge olarak kalır.

## Adım 5: Düğmenin başlığını yapılandırın

Metinsiz bir düğme kafa karıştırıcıdır. `SetCaption` yöntemi, son kullanıcının göreceği etiketi tanımlar.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Boyut, yazı tipi veya makro adı gibi diğer özellikleri de ayarlayabilirsiniz. Hızlı bir demo için “Click Me” başlığı yeterlidir.

## Adım 6: Belgeyi DOCX dosyası olarak kaydedin

Son olarak **belgeyi docx olarak kaydet**. `Save` yöntemi, bellek içindeki temsili diske yazar ve ActiveX denetimini dosyanın içine gömer.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

`ActiveXExample.docx` dosyası artık Microsoft Word (yalnızca Windows) içinde çalışan etkileşimli bir düğme içeriyor. Word’te dosyayı açtığınızda tıklanabilir **etkileşimli düğme ekle** görüntülenir.

> **Not:** Oluşturulan dosyayı macOS’ta veya Office Online’da açarsanız, ActiveX denetimi devre dışı kalır; çünkü bu platformlar ActiveX’i desteklemez.

## Tam, çalıştırılabilir örnek

Tüm parçaları bir araya getirerek, kopyalayıp yapıştırıp çalıştırabileceğiniz eksiksiz bir program aşağıdadır:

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

### Beklenen çıktı

Program çalıştırıldığında şu çıktı verir:

```
Document created successfully: ActiveXExample.docx
```

`ActiveXExample.docx` dosyasını Microsoft Word (Windows) içinde açtığınızda **Click Me** adlı bir düğme görürsünüz. Varsayılan olarak hiçbir şey yapmaz çünkü bir makro eklenmemiştir; ancak denetim tamamen işlevseldir ve daha sonra bir VBA makrosuna bağlanabilir.

## Yaygın varyasyonlar ve kenar durumları

| Senaryo | Nasıl ele alınır |
|----------|------------------|
| **Düğmeye bir makro ekleyin** | Denetimi ekledikten sonra Word nesne modelini (`Microsoft.Office.Interop.Word`) kullanarak `commandButton.MacroName = "MyMacro"` şeklinde bir makro adı atayın (COM interop gerekir). |
| **Düğme boyutunu değiştirin** | `commandButton.SetSize(width, height)` çağrısını yapın; genişlik ve yükseklik puan cinsindendir. |
| **Diğer ActiveX türlerini ekleyin** | `Forms2OleControlType.CommandButton` yerine `Forms2OleControlType.CheckBox`, `ComboBox` vb. kullanın. |
| **Windows dışı platformları hedefleyin** | ActiveX yalnızca Windows’tadır; çapraz platform etkileşimi için içerik denetimlerini (`InsertContentControl`) düşünün. |
| **Bir belgede birden fazla düğme** | Her düğme için adım 3‑5’i tekrarlayın, builder’ın imlecini gerektiği gibi hareket ettirin (`builder.Writeln();`). |

## Sağlam bir uygulama için pro ipuçları

* **Nesneleri serbest bırakın** – Daha büyük bir uygulama içinde çalışıyorsanız, `Document` ve `DocumentBuilder`’ı `using` bloklarıyla sararak yönetilmeyen kaynakları hızlıca serbest bırakın.
* **Sürüm uyumluluğu** – Aspose.Words 24.10+ ActiveX eklemeyi tam olarak destekler. Daha eski sürümler farklı bir API çağrısı gerektirebilir.
* **Test** – Güvenlik ayarları varsayılan olarak ActiveX denetimlerini engelleyebileceği için, oluşturulan DOCX’i hedef Word sürümünde mutlaka test edin.
* **Güvenlik** – Belgeyi dışarı dağıtıyorsanız, varsa makroyu imzalayın ve dosyanın ActiveX bileşenleri içerdiğini kullanıcıları bilgilendirin.

## Sonuç

Artık C# kullanarak bir Word belgesine **ActiveX ekleme** denetimlerini nasıl ekleyeceğinizi biliyorsunuz. Rehber, belge oluşturma, **ActiveX denetimi ekle**, **komut düğmesi ekle**, düğme başlığını özelleştirme ve **belgeyi docx olarak kaydet** konularını kapsadı. Tam ve çalıştırılabilir kodla, iç araçlar, raporlar veya veri girişi formları için etkileşimli Word dosyaları oluşturmaya hemen başlayabilirsiniz.

### Sonraki adımlar

* VBA makrosu bağlayarak **etkileşimli düğme ekle** olaylarını keşfedin.
* Komut düğmesini, **ActiveX denetimi ekle** → `Forms2OleControlType.CheckBox` gibi diğer ActiveX türleriyle değiştirin.
* ActiveX denetimlerini **Aspose.Words** içerik denetimleriyle birleştirerek daha zengin kullanıcı deneyimleri oluşturun.
* Daha derin özelleştirme için Aspose.Words belgelerindeki [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) sayfasını inceleyin.

Kodla denemeler yapmaktan, kendi iş akışınıza uyarlamaktan ve sonuçları yorumlarda paylaşmaktan çekinmeyin!


## Bir Sonraki Öğrenmeniz Gerekenler


Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakın konuları kapsar. Her kaynak, adım adım açıklamalarla tam çalışan kod örnekleri içerir ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olur.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}