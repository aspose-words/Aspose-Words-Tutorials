---
category: general
date: 2026-12-01
description: Fügen Sie eine Befehls-Schaltfläche mit ActiveX in ein Dokument ein.
  Erfahren Sie, wie Sie eine interaktive Schaltfläche hinzufügen, den Schaltflächentext
  festlegen und ein ActiveX-Steuerelement in wenigen Schritten einbinden.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: de
lastmod: 2026-12-01
og_description: Befehls-Schaltfläche mit ActiveX-Steuerelementen einfügen. Diese Anleitung
  zeigt, wie man eine interaktive Schaltfläche hinzufügt, den Schaltflächentext festlegt
  und ein ActiveX-Steuerelement schnell einfügt.
og_image_alt: Diagram of a document with an inserted command button
og_title: Einfügen einer Befehlsschaltfläche mit ActiveX – Schritt‑für‑Schritt‑Anleitung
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
title: Befehlsschaltfläche in ein Dokument einfügen mit ActiveX‑Steuerelementen
url: /de/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Command button in ein Dokument einfügen mit ActiveX-Steuerelementen

Wenn Sie **command button einfügen** in ein Dokument müssen, zeigt dieses Tutorial den kompletten Prozess. Sie sehen, wie Sie eine interaktive Schaltfläche hinzufügen, ihre Beschriftung festlegen und das ActiveX‑Steuerelement mit nur wenigen Codezeilen einbetten.

Viele Entwickler fragen sich **wie man button** Objekte zu einem Word‑ähnlichen Layout hinzuzufügen, ohne die komplette UI zu öffnen. Am Ende dieses Leitfadens haben Sie ein wiederverwendbares Snippet, das mit jeder OLE‑aware Builder‑Bibliothek funktioniert, und Sie verstehen die Fallstricke bei Größe, Positionierung und Caption‑Verwaltung.

## Voraussetzungen

* Ein .NET‑Projekt, das .NET 6 oder höher targetiert (der Code funktioniert auch mit .NET Framework 4.8).  
* Ein Verweis auf die document‑building Bibliothek, die `builder.insertForms2OleControl` bereitstellt.  
* Grundlegende Kenntnisse in C# und OLE/ActiveX‑Konzepten.

Es werden keine zusätzlichen NuGet‑Pakete über die Builder‑Bibliothek hinaus benötigt.

## Command button mit dem Document Builder einfügen

Der erste Schritt besteht darin, die Methode `insertForms2OleControl` des Builders aufzurufen. Diese Methode erstellt ein OLE‑Steuerelement vom Typ **CommandButton** und gibt eine `Forms2OleControl`‑Instanz zurück, die Sie weiter konfigurieren können.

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

**Warum das funktioniert:**  
`InsertForms2OleControl` registriert das Steuerelement als OLE‑Objekt, das das Host‑Dokument wie jedes andere eingebettete Element behandelt. Die Methode gibt einen stark typisierten Wrapper (`Forms2OleControl`) zurück, der Eigenschaften wie `Caption`, `Enabled` und Ereignis‑Hooks bereitstellt.

## Interaktive Schaltfläche zum Layout hinzufügen

Nachdem das Steuerelement im Dokument vorhanden ist, möchten Sie es möglicherweise optisch hervorheben oder zusätzliches UI‑Verhalten anhängen. Der Builder stellt typischerweise Methoden bereit, um Eigenschaften direkt am zurückgegebenen Objekt zu setzen.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Pro‑Tipp:** Wenn Sie das Dokument an Benutzer verteilen, die unterschiedliche DPI‑Einstellungen haben, bevorzugen Sie Punkt‑Einheiten (wie gezeigt) statt Pixelwerten. Das stellt sicher, dass die Schaltfläche auf verschiedenen Geräten korrekt skaliert.

## Beschriftung (Caption) der Schaltfläche festlegen

Eine der häufigsten Anforderungen ist, **button text** festzulegen, damit Benutzer wissen, was das Steuerelement tut. Die Eigenschaft `Caption` bestimmt die sichtbare Beschriftung des CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Wenn Sie die Caption später basierend auf Laufzeitbedingungen ändern müssen, weisen Sie einfach einen neuen String `Caption` zu. Die Änderung wird im OLE‑Stream gespeichert, sodass das Dokument beim nächsten Öffnen den neuen Text anzeigt.

## ActiveX‑Steuerelement hinzufügen – abschließende Überlegungen

Wenn Sie **activex control** Objekte hinzufügen, beachten Sie Folgendes:

| Überlegung                  | Empfehlung                                                |
|------------------------------|-----------------------------------------------------------|
| Sicherheitseinstellungen    | Stellen Sie sicher, dass die Host‑Anwendung dem ActiveX‑Steuerelement vertraut. |
| Kompatibilität               | Testen Sie auf der niedrigsten Office‑Version, die Sie unterstützen möchten. |
| Ereignisbehandlung           | Die meisten Builder ermöglichen das Binden von VBA‑ oder .NET‑Ereignissen nach dem Einfügen. |
| Serialisierung               | Speichern Sie das Dokument nach jeder Änderung, um Datenverlust zu vermeiden. |

Unten finden Sie eine kompakte Version, die alle Schritte in einer einzigen Methode kombiniert, die Sie im gesamten Projekt wiederverwenden können:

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

**Wie man button hinzufügt** mit dem Helfer:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Das Ausführen des Programms erzeugt ein Dokument, das einen voll funktionsfähigen CommandButton enthält, der bereit für die Benutzerinteraktion ist.

## Erwartete Ausgabe

Wenn Sie das erzeugte Dokument in einem kompatiblen Host (z. B. Microsoft Word) öffnen, sollten Sie Folgendes sehen:

* Eine rechteckige Schaltfläche, die 200 pt vom linken Rand und 100 pt vom oberen Rand positioniert ist.  
* Die Größe der Schaltfläche beträgt 150 pt × 50 pt.  
* Die Beschriftung lautet **Click Me** (oder welche Caption Sie angegeben haben).  

Ein Klick auf die Schaltfläche löst ihre Standardaktion aus (in der Regel ein Makro‑Platzhalter), sofern Sie keinen benutzerdefinierten Ereigniscode anhängen.

## Häufige Fallstricke und wie man sie vermeidet

| Symptom                              | Ursache                              | Lösung |
|--------------------------------------|--------------------------------------|--------|
| Button erscheint als leeres Feld     | Host‑Anwendung blockiert ActiveX     | Sicherheitseinstellungen anpassen oder das Steuerelement signieren. |
| Caption wird nicht angezeigt        | Falsche Eigenschaft (`Text` vs `Caption`) | Verwenden Sie `Caption` für CommandButton‑Steuerelemente. |
| Button ist falsch ausgerichtet       | Mischung aus Pixel‑ und Punkt‑Einheiten | Punkte verwenden; der Builder erwartet Punkte. |

## Nächste Schritte

* **Add interactive button** Aktionen hinzufügen, indem Sie das Steuerelement mit einem VBA‑Makro oder einem .NET‑Ereignishandler verknüpfen.  
* Weitere ActiveX‑Steuerelemente (z. B. `CheckBox`, `ComboBox`) mit demselben `InsertForms2OleControl`‑Muster erkunden.  
* Wenn Sie **add interactive button** über mehrere Seiten hinweg benötigen, kapseln Sie die Einfügelogik in einer Hilfsklasse, wie oben gezeigt, ein.

### Fazit

Sie wissen jetzt, wie man **command button** in ein Dokument **einfügt**, **add interactive button** Funktionen **hinzufügt**, **button text** **setzt** und korrekt **activex control** **hinzufügt** mithilfe eines einfachen C#‑Snippets. Experimentieren Sie mit verschiedenen Größen, Captions und Ereignisbindungen, um die Schaltfläche an den Workflow Ihrer Anwendung anzupassen.

Viel Spaß beim Coden und teilen Sie gerne Ihre Variationen in den Kommentaren!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Codebeispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, zusätzliche API‑Features zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [How to Insert ActiveX Button in Word – Set Button Caption](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [How to set button position in a Word document with Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Create a blank Word document and add an ActiveX button (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}