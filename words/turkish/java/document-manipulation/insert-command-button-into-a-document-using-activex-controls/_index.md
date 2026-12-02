---
category: general
date: 2026-12-01
description: ActiveX ile bir belgeye komut düğmesi ekleyin. Etkileşimli düğme eklemeyi,
  düğme metnini ayarlamayı ve birkaç adımda ActiveX kontrolü eklemeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: tr
lastmod: 2026-12-01
og_description: ActiveX denetimlerini kullanarak komut düğmesi ekleyin. Bu kılavuz,
  etkileşimli bir düğme eklemeyi, düğme metnini ayarlamayı ve ActiveX denetimini hızlıca
  eklemeyi gösterir.
og_image_alt: Diagram of a document with an inserted command button
og_title: ActiveX ile Komut Düğmesi Ekleme – Adım Adım Rehber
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
title: ActiveX denetimlerini kullanarak bir belgeye komut düğmesi ekleme
url: /tr/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# ActiveX denetimlerini kullanarak bir belgeye komut düğmesi ekleme

If you need to **insert command button** into a document, this tutorial shows the complete process. You’ll see how to add an interactive button, set its caption, and embed the ActiveX control with just a few lines of code.

Many developers wonder **how to add button** objects to a Word‑style layout without opening the full UI. By the end of this guide you’ll have a reusable snippet that works with any OLE‑aware builder library, and you’ll understand the pitfalls of sizing, positioning, and caption handling.

## Önkoşullar

* .NET 6 veya daha yeni bir hedefe sahip .NET projesi (kod ayrıca .NET Framework 4.8'de de çalışır).  
* `builder.insertForms2OleControl` öğesini sunan belge‑oluşturma kütüphanesine bir referans.  
* C# ve OLE/ActiveX kavramlarına temel aşinalık.

Builder kütüphanesinin kendisi dışında ek NuGet paketlerine gerek yok.

## Belge oluşturucu ile komut düğmesi ekleme

İlk adım, oluşturucunun `insertForms2OleControl` metodunu çağırmaktır. Bu metod, **CommandButton** türünde bir OLE denetimi oluşturur ve daha fazla yapılandırabileceğiniz bir `Forms2OleControl` örneği döndürür.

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

**Neden bu çalışır:**  
`InsertForms2OleControl` denetimi bir OLE nesnesi olarak kaydeder, bu da ana belgeye diğer gömülü öğeler gibi davranır. Metod, `Caption`, `Enabled` ve olay kancaları gibi özellikleri ortaya çıkaran güçlü tipli bir sarmalayıcı (`Forms2OleControl`) döndürür.

## Düzenine etkileşimli düğme ekleme

Denetim belge içinde mevcut olduktan sonra, onu görsel olarak ayırt edebilir veya ek UI davranışı ekleyebilirsiniz. Oluşturucu genellikle döndürülen nesne üzerinde doğrudan özellik ayarlama metodları sağlar.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro tip:** Belgeyi farklı ekran DPI ayarlarına sahip kullanıcılara dağıtmayı planlıyorsanız, piksel değerleri yerine nokta birimlerini (gösterildiği gibi) tercih edin. Bu, düğmenin cihazlar arasında doğru ölçeklenmesini sağlar.

## Düğme metnini (başlık) ayarlama

En yaygın gereksinimlerden biri, kullanıcıların denetimin ne yaptığını bilmeleri için **set button text** yapmaktır. `Caption` özelliği, CommandButton üzerindeki görünen etiketi kontrol eder.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Daha sonra çalışma zamanı koşullarına göre başlığı değiştirmek isterseniz, sadece `Caption`'a yeni bir string atayın. Değişiklik OLE akışında kalıcıdır, böylece belge bir sonraki açılışta yeni metni gösterir.

## ActiveX denetimi ekleme – son değerlendirmeler

When you **add activex control** objects, keep the following in mind:

| Düşünülmesi gereken          | Öneri                                                       |
|------------------------------|------------------------------------------------------------|
| Güvenlik ayarları            | Ana uygulamanın ActiveX denetimine güvenmesini sağlayın.   |
| Uyumluluk                    | Desteklemeyi planladığınız en düşük Office sürümünde test edin. |
| Olay işleme                  | Çoğu oluşturucu, eklemeden sonra VBA veya .NET olaylarını bağlamanıza izin verir. |
| Serileştirme                 | Veri kaybını önlemek için her değişiklikten sonra belgeyi kaydedin. |

Aşağıda, tüm adımları tek bir yöntemde birleştiren kompakt bir sürüm bulunmaktadır; bu yöntemi projeniz boyunca yeniden kullanabilirsiniz:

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

**Yardımcıyı kullanarak **How to add button**:**  

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Programı çalıştırmak, kullanıcı etkileşimine hazır tam işlevsel bir CommandButton içeren bir belge oluşturur.

## Beklenen çıktı

Uyumlu bir ana programda (ör. Microsoft Word) oluşturulan belgeyi açtığınızda şunları görmelisiniz:

* Sol kenardan 200 pt, üst kenardan 100 pt konumlandırılmış dikdörtgen bir düğme.  
* Düğmenin boyutu 150 pt × 50 pt.  
* Etiket **Click Me** (veya verdiğiniz herhangi bir başlık) olarak gösterir.  

Düğmeye tıklamak, özel bir olay kodu eklemediğiniz sürece varsayılan eylemini (genellikle bir makro yer tutucusu) tetikler.

## Yaygın tuzaklar ve nasıl önlenir

| Belirti                              | Neden                              | Çözüm |
|--------------------------------------|------------------------------------|-------|
| Düğme boş bir kutu olarak görünür   | Ana uygulama ActiveX'i engelliyor | Güvenlik ayarlarını düzenleyin veya denetimi imzalayın. |
| Başlık gösterilmiyor                 | Yanlış özellik (`Text` yerine `Caption`) | CommandButton denetimleri için `Caption` kullanın. |
| Düğme hizalanmamış                   | Piksel ve nokta birimlerinin karıştırılması | Nokta birimlerini kullanın; oluşturucu nokta birimlerini bekler. |

## Sonraki adımlar

* **Add interactive button** eylemlerini denetimi bir VBA makrosuna veya .NET olay işleyicisine bağlayarak ekleyin.  
* Aynı `InsertForms2OleControl` desenini kullanarak diğer ActiveX denetimlerini (ör. `CheckBox`, `ComboBox`) keşfedin.  
* Birden fazla sayfada **add interactive button** eklemeniz gerekiyorsa, yukarıda gösterildiği gibi ekleme mantığını bir yardımcı sınıfa kapsülle.

---

### Sonuç

Artık bir belgeye **insert command button** eklemeyi, **add interactive button** özelliklerini eklemeyi, **set button text** ayarlamayı ve basit bir C# kod parçacığıyla **add activex control**'u doğru şekilde yapmayı biliyorsunuz. Farklı boyutlar, başlıklar ve olay bağlamalarıyla deney yaparak düğmeyi uygulamanızın iş akışına göre özelleştirin.

Kodlamaktan keyif alın ve yorumlarda varyasyonlarınızı paylaşmaktan çekinmeyin!

## Sonra Ne Öğrenmelisiniz?

Aşağıdaki öğreticiler, bu rehberde gösterilen tekniklere dayanan yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini öğrenmenize ve kendi projelerinizde alternatif uygulama yaklaşımlarını keşfetmenize yardımcı olacak adım adım açıklamalar içeren tam çalışan kod örnekleri sunar.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}