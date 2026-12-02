---
category: general
date: 2026-12-01
description: Python'da boş bir Word belgesi oluşturun, ardından bir şekle gölge eklemeyi,
  gölge efektini uygulamayı ve şık belgeler için gölge opaklığını değiştirmeyi öğrenin.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- how to add shadow
- add shadow to shape
- apply shadow effect
- change shadow opacity
language: tr
lastmod: 2026-12-01
og_description: Python'da boş bir Word belgesi oluşturun, ardından bir şekle gölge
  ekleyin, gölge efektini uygulayın ve cilalı belgeler için gölge opaklığını değiştirin.
og_image_alt: Illustration of create blank word document with a shape featuring a
  shadow effect
og_title: Python'da boş bir Word belgesi oluştur ve şekle gölge ekle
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
title: Python'da boş Word belgesi oluştur ve şekle gölge ekle
url: /tr/python/images-shapes/create-blank-word-document-and-add-shadow-to-shape-in-python/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Boş bir Word belgesi oluşturun ve Python’da şekle gölge ekleyin

Eğer **Aspose.Words for Python** ile **boş bir Word belgesi oluşturmanız** gerekiyorsa, bu kılavuz tam adımları gösterir. Ayrıca **şekle gölge eklemeyi**, **gölge efektini uygulamayı** ve **gölge opaklığını değiştirmeyi** profesyonel bir görünüm elde etmek için öğreneceksiniz.

Boş bir belge, her Word otomasyon görevinin tuvali gibidir. Bu öğreticinin sonunda bir `.docx` dosyası oluşturabilecek, bir şekil ekleyebilecek ve gölgesinin görünümünü birkaç satır Python kodu ile özelleştirebileceksiniz.

## Gereksinimler

Başlamadan önce şunların yüklü olduğundan emin olun:

* Python 3.8 veya daha yeni bir sürüm.
* `aspose-words` paketi (`pip install aspose-words`).
* Python programlamaya temel aşinalık.
* Tercih ettiğiniz bir IDE veya metin düzenleyici.

Bu ön koşullar, kodun ek yapılandırma gerektirmeden çalışmasını sağlar.

## Boş Word belgesi oluşturma – başlangıç ayarları

İlk adım, boş bir `Document` nesnesi oluşturmaktır. Bu nesne, daha sonra içerikle doldurabileceğiniz tamamen boş bir Word dosyasını temsil eder.

```python
import aspose.words as aw

# Step 1: Create a new blank document
doc = aw.Document()
```

`aw.Document()` hiçbir paragraf, tablo veya şekil içermeyen bir `.docx` dosyasının bellek içi temsilini oluşturur. Temiz bir sayfadan başlamak, ekleyeceğiniz tüm biçimlendirmelerin tamamen sizin kontrolünüzde olmasını sağlar.

## Belgeye bir şekil ekleyin

Gölge yalnızca bir çizim nesnesine uygulanabilir. Burada ilk sayfaya basit bir dikdörtgen şekli ekliyoruz.

```python
# Step 2: Insert a rectangle shape
builder = aw.DocumentBuilder(doc)
builder.insert_shape(aw.drawing.ShapeType.RECTANGLE, 100, 50)  # width=100pt, height=50pt
```

`DocumentBuilder`, nesneleri eklemek için kullanışlı bir API sağlar. Şekil, belgenin düğüm ağacının ilk çocuğu olur; bu, şekli elde eden bir sonraki adım için gereklidir.

## Şekle gölge ekleme

Şimdi az önce eklediğimiz şekli bulup gölgesini etkinleştiriyoruz. `ShadowFormat` nesnesi, gölgenin tüm görsel yönlerini kontrol eder.

```python
# Step 3: Retrieve the first shape (index 0) and make the shadow visible
shape = doc.get_child(aw.NodeType.SHAPE, 0, True)
shadow = shape.shadow_format
shadow.visible = True
```

`visible` özelliğini `True` olarak ayarlamak gölgeyi açar. Belge hiç şekil içermiyorsa, `get_child` bir hata fırlatır; bu yüzden bu yöntemi çağırmadan önce bir şeklin var olduğundan emin olun (önceki adımda yaptığımız gibi).

## Gölge efekt ayarlarını uygulama

Bir gölgenin görünümü, offset, bulanıklık yarıçapı ve renk ile tanımlanır. Bu değerleri ayarlayarak gerçek dünya aydınlatmasını taklit edebilirsiniz.

```python
# Step 4: Configure shadow appearance
shadow.offset_x = 5          # Horizontal offset in points
shadow.offset_y = 5          # Vertical offset in points
shadow.blur = 3              # Blur radius – larger values create softer edges
shadow.color = aw.drawing.Color.black
```

* `offset_x` ve `offset_y`, gölgeyi şekle göre hareket ettirir.
* `blur`, gölgenin kenarının ne kadar bulanık görüneceğini belirler.
* `color`, istediğiniz herhangi bir RGB değerini seçmenizi sağlar; siyah yaygın bir varsayılandır.

Bu parametreler, çoğu belge için **gölge efektini uygulama** mantığını oluşturur.

## İnce ayar için gölge opaklığını değiştirme

Opaklık, gölgenin ne kadar şeffaf göründüğünü kontrol eder. `0` değeri tamamen şeffaf, `1` değeri ise tamamen opaktır.

```python
# Step 5: Adjust shadow transparency
shadow.opacity = 0.5   # 50 % opacity – semi‑transparent shadow
```

`opacity` değerini ayarlayarak hafif derinlik ipuçları ya da cesur, dramatik gölgeler yaratabilirsiniz. Bu, öğreticinin **gölge opaklığını değiştirme** bölümünü tamamlar.

## Belgeyi kaydetme

Gölgeyi yapılandırdıktan sonra belgeyi diske yazın. Oluşan dosyayı Microsoft Word’de açarak efekti doğrulayabilirsiniz.

```python
# Step 6: Save the document
output_path = "ShadowShape.docx"
doc.save(output_path)
print(f"Document saved to {output_path}")
```

*ShadowShape.docx* dosyasını açtığınızda, her iki yönde 5 pt offsetli yumuşak, yarı şeffaf bir gölgeye sahip bir dikdörtgenin bulunduğu boş bir sayfa göreceksiniz.

![Result of create blank word document with a shape featuring a shadow effect](https://example.com/placeholder-image.png){: .center-image alt="Gölge efekti içeren bir şekille boş Word belgesi oluşturmanın sonucu"}

*Yukarıdaki görsel, son çıktıyı gösterir: uygulanabilir bir gölgeye sahip bir dikdörtgen şekli.*

## Tam çalıştırılabilir örnek

Tüm adımları bir araya getirdiğinizde, hemen çalıştırabileceğiniz bağımsız bir betik elde edersiniz.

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

**Beklenen çıktı:** *ShadowShape.docx* adlı bir dosya; içinde 5 pt offsetli, %50 opaklıkta, bulanık bir gölgeye sahip bir dikdörtgen bulunan tek sayfa.

## Yaygın hatalar ve en iyi uygulama ipuçları

* **Şeklin varlığı:** `shadow_format` özelliğine erişmeden önce her zaman bir şekil ekleyin. Mevcut olmayan bir şekli almaya çalışmak `ValueError` oluşturur.
* **Birimler:** Offset ve bulanıklık puan (pt) cinsindendir (1 pt = 1/72 in). Bu sayıları belge düzenine göre ayarlayın.
* **Performans:** Birçok şekle gölge eklemek dosya boyutunu artırabilir. Başlıklar veya vurgulama grafikleri gibi durumlarda ölçülü kullanın.
* **Renk tutarlılığı:** Belgeniz kurumsal bir renk paleti kullanıyorsa, `shadow.color` değerini bu palete göre ayarlayarak tutarlı bir görünüm elde edin.

## Sonuç

Artık Python’da **boş bir Word belgesi oluşturmayı**, **şekle gölge eklemeyi**, **gölge efektini uygulamayı** ve **gölge opaklığını değiştirmeyi** biliyorsunuz; böylece profesyonel bir görsel stil elde edebilirsiniz. Tam örnek, birden fazla şekil, degrade gölgeler veya kullanıcı girdisine dayalı dinamik opaklık gibi daha karmaşık senaryolar için genişletilebilecek minimal ama işlevsel bir iş akışı gösterir.

### Sıradaki adımınız ne?

* Farklı `ShapeType` değerleri (ör. `ELLIPSE`, `CLOUD`) ile **şekle gölge eklemeyi** keşfedin.
* Gölgeyi, keskin kenarlar veya yansımalar gibi diğer biçimlendirme seçenekleriyle birleştirin.
* Rapor paketinizde tutarlı gölge stillerini eklemek için mevcut belgelerin toplu işlenmesini otomatikleştirin.

Parametrelerle denemeler yapmaktan ve bu tekniği kendi belge‑oluşturma hatlarınızda kullanmaktan çekinmeyin. İyi kodlamalar!

## Bir sonraki öğrenmeniz gerekenler

Aşağıdaki öğreticiler, bu kılavuzda gösterilen tekniklere dayanan ve yakından ilgili konuları kapsar. Her kaynak, ek API özelliklerini ustalaşmanız ve projelerinizde alternatif uygulama yaklaşımlarını keşfetmeniz için adım adım açıklamalı tam çalışan kod örnekleri içerir.

- [Create Blank Word Document and Add Shadow to Shape – Full Python Guide](/words/english/python-net/images-shapes/create-blank-word-document-and-add-shadow-to-shape-full-pyth/)
- [How to add shadow to a Word shape using Python](/words/english/python-net/images-shapes/how-to-add-shadow-to-a-word-shape-using-python/)
- [Add Shadow to Shape in Word with Python – Complete Guide](/words/english/python-net/images-shapes/add-shadow-to-shape-in-word-with-python-complete-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}