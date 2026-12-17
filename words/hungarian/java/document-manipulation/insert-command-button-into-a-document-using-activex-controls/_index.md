---
category: general
date: 2026-12-01
description: Parancsgomb beszúrása egy dokumentumba ActiveX-szel. Tanulja meg, hogyan
  adjon hozzá interaktív gombot, állítsa be a gomb szövegét, és néhány lépésben helyezzen
  el ActiveX vezérlőt.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: hu
lastmod: 2026-12-01
og_description: Parancsgomb beszúrása ActiveX-vezérlőkkel. Ez az útmutató bemutatja,
  hogyan lehet interaktív gombot hozzáadni, beállítani a gomb szövegét, és gyorsan
  ActiveX-vezérlőt hozzáadni.
og_image_alt: Diagram of a document with an inserted command button
og_title: Parancsgomb beszúrása ActiveX-szel – lépésről‑lépésre útmutató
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
title: Parancsgomb beszúrása egy dokumentumba ActiveX vezérlők használatával
url: /hu/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Parancsgomb beszúrása egy dokumentumba ActiveX vezérlők segítségével

Ha szükséged van **parancsgomb beszúrására** egy dokumentumba, ez a bemutató a teljes folyamatot mutatja be. Meg fogod látni, hogyan lehet interaktív gombot hozzáadni, beállítani a feliratát, és beágyazni az ActiveX vezérlőt csak néhány kódsorral.

Sok fejlesztő kíváncsi, **hogyan lehet gombot hozzáadni** objektumokat egy Word‑szerű elrendezéshez a teljes felhasználói felület megnyitása nélkül. A útmutató végére egy újrahasználható kódrészletet kapsz, amely bármely OLE‑tudatos építőkönyvtárral működik, és megérted a méretezés, pozicionálás és feliratkezelés buktatóit.

## Előfeltételek

* Egy .NET projekt, amely a .NET 6 vagy újabb verzióra céloz (a kód .NET Framework 4.8-on is működik).  
* Hivatkozás a dokumentum‑építő könyvtárra, amely biztosítja a `builder.insertForms2OleControl` metódust.  
* Alapvető ismeretek a C# és az OLE/ActiveX koncepciókról.

A builder könyvtáron kívül nincs szükség további NuGet csomagokra.

## Parancsgomb beszúrása a dokumentumépítővel

Az első lépés a builder `insertForms2OleControl` metódusának meghívása. Ez a metódus **CommandButton** típusú OLE vezérlőt hoz létre, és egy `Forms2OleControl` példányt ad vissza, amelyet tovább konfigurálhatsz.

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

**Miért működik:**  
`InsertForms2OleControl` regisztrálja a vezérlőt OLE objektumként, amelyet a gazda dokumentum bármely más beágyazott elemként kezel. A metódus egy erősen típusos burkolót (`Forms2OleControl`) ad vissza, amely olyan tulajdonságokat tesz elérhetővé, mint a `Caption`, `Enabled`, és az eseménykapcsolók.

## Interaktív gomb hozzáadása az elrendezéshez

Miután a vezérlő már a dokumentumban van, lehet, hogy vizuálisan meg szeretnéd különböztetni, vagy további UI viselkedést szeretnél hozzákapcsolni. A builder általában olyan metódusokat biztosít, amelyekkel közvetlenül a visszaadott objektum tulajdonságait állíthatod be.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro tipp:** Ha a dokumentumot olyan felhasználóknak tervezed terjeszteni, akiknek különböző képernyő DPI beállításaik vannak, részesítsd előnyben a pont egységeket (ahogy a példában látható), a pixel értékek helyett. Ez biztosítja, hogy a gomb megfelelően méreteződjön az eszközökön.

## Gomb szövegének (felirat) beállítása

Az egyik leggyakoribb követelmény, hogy **beállítsd a gomb szövegét**, hogy a felhasználók tudják, mit csinál a vezérlő. A `Caption` tulajdonság szabályozza a CommandButton látható feliratát.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Ha később a futásidejű feltételek alapján meg kell változtatnod a feliratot, egyszerűen rendelj egy új karakterláncot a `Caption`-hez. A változás az OLE adatfolyamban tárolódik, így a dokumentum a következő megnyitáskor az új szöveget mutatja.

## ActiveX vezérlő hozzáadása – végső megfontolások

Amikor **activex vezérlő** objektumokat adsz hozzá, tartsd szem előtt a következőket:

| Biztonsági beállítások | Ajánlás |
|------------------------|----------|
| Security settings | Győződj meg róla, hogy a gazda alkalmazás megbízik az ActiveX vezérlőben. |
| Compatibility | Teszteld a legalsó Office verzióval, amelyet támogatni szeretnél. |
| Event handling | A legtöbb builder lehetővé teszi VBA vagy .NET események kötését a beszúrás után. |
| Serialization | Mentsd a dokumentumot minden módosítás után, hogy elkerüld az adatvesztést. |

Az alábbiakban egy kompakt változat látható, amely egyetlen metódusba egyesíti az összes lépést, és újrahasználható a projektedben:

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

**Hogyan adj hozzá gombot** a segédeszközzel:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

A program futtatása egy olyan dokumentumot hoz létre, amely egy teljesen működőképes CommandButton-t tartalmaz, készen áll a felhasználói interakcióra.

## Várt kimenet

Amikor megnyitod a generált dokumentumot egy kompatibilis gazdában (például Microsoft Word), a következőket kell látnod:

* Egy téglalap alakú gomb, amely 200 pt-re van a bal széltől és 100 pt-re a felső szélétől.  
* A gomb mérete 150 pt × 50 pt.  
* A felirat **Click Me** (vagy bármilyen általad megadott felirat).  

A gomb megnyomása elindítja az alapértelmezett műveletet (általában egy makróhelyettesítő), hacsak nem csatolsz egyedi eseménykódot.

## Gyakori buktatók és hogyan kerüld el őket

| Tünet | Ok | Megoldás |
|-------|----|----------|
| A gomb üres dobozként jelenik meg | Host application blocks ActiveX | Állítsd be a biztonsági beállításokat, vagy írd alá a vezérlőt. |
| A felirat nem jelenik meg | Wrong property (`Text` vs `Caption`) | `Caption` használata a CommandButton vezérlőkhöz. |
| A gomb rosszul van igazítva | Mixing pixel and point units | Maradj a pont egységnél; a builder pontokat vár. |

## Következő lépések

* **Interaktív gomb** műveletek hozzáadása a vezérlő VBA makróhoz vagy .NET eseménykezelőhöz való összekapcsolásával.  
* Fedezz fel más ActiveX vezérlőket (például `CheckBox`, `ComboBox`) ugyanazzal a `InsertForms2OleControl` mintával.  
* Ha több oldalon is **interaktív gombot** kell hozzáadnod, foglald össze a beszúrási logikát egy segédosztályban, ahogy fent bemutattuk.

---

### Következtetés

Most már tudod, hogyan **parancsgombot szúrj be** egy dokumentumba, hogyan **adj hozzá interaktív gomb** funkciókat, hogyan **állítsd be a gomb szövegét**, és hogyan **adj hozzá activex vezérlőt** egy egyszerű C# kódrészlet segítségével. Kísérletezz különböző méretekkel, feliratokkal és eseménykötésekkel, hogy a gombot az alkalmazásod munkafolyamatához igazítsd.

Boldog kódolást, és nyugodtan oszd meg változataidat a hozzászólásokban!

## Mit érdemes legközelebb megtanulni?

A következő bemutatók szorosan kapcsolódó témákat fednek le, amelyek a jelen útmutatóban bemutatott technikákra épülnek. Minden forrás teljesen működő kódrészleteket tartalmaz lépésről‑lépésre magyarázatokkal, hogy segítsenek elsajátítani további API funkciókat és alternatív megvalósítási megközelítéseket a saját projektjeidben.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}