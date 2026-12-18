---
category: general
date: 2026-11-28
description: C# kullanarak bir Word belgesine ActiveX komut düğmesi eklemeyi öğrenin.
  Komut düğmesi ekleyin, düğme başlığını ayarlayın ve Aspose.Words ile etkileşimli
  bir düğme oluşturun.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: tr
lastmod: 2026-11-28
og_description: C# kullanarak bir Word belgesine ActiveX komut düğmesi nasıl eklenir?
  Düğme eklemek, başlığını ayarlamak ve etkileşimli bir düğme oluşturmak için adım
  adım kılavuzu izleyin.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Word belgesine ActiveX düğmesi ekleme (C#) – tam rehber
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
title: Word belgesine ActiveX düğmesi ekleme (C#)
url: /tr/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Word belgesine ActiveX düğmesi ekleme (C#)

Word dosyasına **ActiveX ekleme** kontrollerini nasıl ekleyeceğinizi öğrenmeniz gerekiyorsa, bu kılavuz Aspose.Words for .NET ile tam adımları gösterir. **Komut düğmesi ekleyecek**, **düğme başlığını ayarlayacak** ve belge açıldığında çalışan **etkileşimli düğme oluşturacaksınız**.

Word belgesinde etkileşimli bir düğme oluşturmak, formlar, şablonlar veya son kullanıcıların bir makro ya da harici bir eylemi tetiklemesi gereken herhangi bir senaryo için faydalıdır. Aşağıdaki bölümler, proje kurulumundan son *.docx* dosyasının testine kadar her detayı adım adım gösterir.

## Önkoşullar

- .NET 6.0 SDK veya daha yeni bir sürüm yüklü  
- Visual Studio 2022 (veya C# destekleyen herhangi bir IDE)  
- Aktif bir Aspose.Words for .NET lisansı (ücretsiz deneme değerlendirme için çalışır)  
- C# ve Word belge kavramlarına temel aşinalık  

Aspose.Words dışındaki ek NuGet paketlerine gerek yok.

## Adım 1: Projenizde Aspose.Words'ı kurun

1. Yeni bir konsol projesi oluşturun:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Aspose.Words paketini ekleyin:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. `Program.cs` dosyasını açın; basitlik açısından tüm kodu burada yazacaksınız.

> **Pro tip:** Ücretli bir lisansınız varsa, değerlendirme filigranlarını önlemek için `Main` başlangıcında `License license = new License(); license.SetLicense("Aspose.Words.lic");` kodunu çağırın.

## Adım 2: Yeni bir boş belge oluşturun

**ActiveX ekleme**'nin ilk kısmı, üzerinde çalışabileceğiniz bir `Document` nesnesine sahip olmaktır.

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

`DocumentBuilder` imleci konumlandırır, metin, resim ekler ve bizim için önemli olan ActiveX kontrollerini ekler.

## Adım 3: Komut düğmesi ekleyin (\"komut düğmesi ekleme\" adımı)

ActiveX kontrolleri `InsertForms2OleControl` yöntemiyle eklenir. Burada sayfada belirli bir konuma bir **komut düğmesi** yerleştiriyoruz.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

`OleControlType.CommandButton` enum değeri, Aspose.Words'a belge Word'de açıldığında tıklama olayları tetikleyebilen bir düğme oluşturmasını söyler.

## Adım 4: Düğme başlığını ayarlayın (\"düğme başlığını ayarlama\" adımı)

Etiketi olmayan bir düğme kafa karıştırıcıdır. Kullanıcıların gördüğü metni tanımlamak için `Caption` özelliğini kullanın.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

`ForeColor`, `BackColor` veya `Font` gibi diğer görsel özellikleri de ayarlayabilirsiniz. Bu özellikler `Forms2OleControl` sınıfının bir parçasıdır ve standart WinForms kontrolleri gibi davranır.

## Adım 5: Düğmeyi içeren belgeyi kaydedin

Düğme artık yapılandırıldı, belgeyi diske kaydedin.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

`CommandButton.docx` dosyasını Microsoft Word'de açtığınızda **Click Me!** etiketiyle bir tıklanabilir düğme göreceksiniz. Makro güvenliği izin veriyorsa, düğmeye tıklamak varsayılan Action'ı tetikler (daha sonra bir VBA makrosuna bağlayabilirsiniz).

## Adım 6: Etkileşimli düğme oluşturun – sonucu test edin

1. Kaydedilen dosyayı Microsoft Word'de açın.  
2. **Design Mode** (Tasarım Modu) kapalıysa, tıklanabilir normal bir düğme görürsünüz.  
3. Özelliklerini düzenlemek veya bir makro atamak için **Design Mode**'a (Geliştirici → Tasarım Modu) geçin.

> **Neden çalışıyor:** ActiveX kontrolü *.docx* paketinin içinde bir OLE nesnesi olarak depolanır. Word, OLE verisini yorumlar ve çalışma zamanında kontrolü render eder, böylece canlı, etkileşimli bir UI öğesi elde edersiniz.

## ActiveX eklemeyi öğrenirken yaygın tuzaklar

| Belirti | Neden | Çözüm |
|---------|-------|-----|
| Düğme Word'de görünmüyor | Dikdörtgen koordinatları sayfa kenar boşluklarının dışında | `builder.PageSetup` kullanarak sayfa boyutlarını alın ve dikdörtgeni içinde tutun |
| Başlık boş | `Caption` özelliği belge kaydedildikten sonra ayarlanmış | `doc.Save` çağırmadan **önce** `Caption`'ı ayarlayın |
| Açılırken güvenlik uyarısı | Word makro/ActiveX güvenlik ayarları | Kullanıcıları belgenin konumu için ActiveX kontrollerini etkinleştirmeleri konusunda yönlendirin veya belgeyi dijital olarak imzalayın |
| Kontrol bozuk görünüyor | Yanlış genişlik/yükseklik oranı | `RectangleF` değerlerini uygun en‑boy oranını koruyacak şekilde ayarlayın (ör. 120 × 30 puan) |

## Tam kaynak kodu – tek dosyada Word belgesi düğmesi oluşturma

Aşağıda **ActiveX ekleme**, **komut düğmesi ekleme**, **düğme başlığını ayarlama** ve **etkileşimli düğme oluşturma** işlemlerini gösteren tam, çalıştırılabilir bir program bulunmaktadır. `Program.cs` olarak kaydedin ve `dotnet run` komutunu çalıştırın.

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

**Beklenen çıktı:** Programı çalıştırdıktan sonra konsol dosya yolunu yazdırır ve oluşturulan `CommandButton.docx` dosyasını açtığınızda sayfanın sol ve üst kenarlarından 100 pt uzaklıkta **Click Me!** etiketiyle bir düğme gösterilir.

## Çözümü genişletin – sonraki adımlar

Artık **ActiveX ekleme**'i bildiğinize ve çalışan bir **Word belgesi düğmesi oluşturma** örneğine sahip olduğunuza göre, şunları keşfedebilirsiniz:

- Düğmeye **VBA makrosu atama** (`commandButton.OnClick = "MyMacro"` Word'in makro editörü aracılığıyla)  
- `CheckBox`, `ComboBox` veya `TextBox` gibi **diğer ActiveX kontrolleri ekleme** (`OleControlType` enum'ını değiştirerek)  
- **Düğmeyi stilize etme**

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [Aspose.Words ile Word belgesine ActiveX düğmesi ekleme](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [ActiveX Düğmeli Word Belgesi Oluşturma – C# Kılavuzu](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}