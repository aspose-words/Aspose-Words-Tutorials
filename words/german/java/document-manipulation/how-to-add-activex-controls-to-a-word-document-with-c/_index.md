---
category: general
date: 2026-11-28
description: Erfahren Sie, wie Sie ActiveX‑Steuerelemente in C# hinzufügen – ActiveX‑Steuerelement
  einfügen, Befehls‑Schaltfläche hinzufügen und das Dokument als DOCX speichern. Schritt‑für‑Schritt‑Anleitung
  für interaktive Word‑Dateien.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to add activex
- insert activex control
- add command button
- add interactive button
- save document as docx
language: de
lastmod: 2026-11-28
og_description: Wie man ActiveX‑Steuerelemente in C# hinzufügt – ActiveX‑Steuerelement
  einfügen, Befehls‑Schaltfläche hinzufügen und Dokument als DOCX speichern. Folgen
  Sie dieser umfassenden Anleitung für interaktive Word‑Dateien.
og_image_alt: Screenshot showing a Word document with an ActiveX command button added
  using C#
og_title: Wie man ActiveX‑Steuerelemente zu einem Word‑Dokument mit C# hinzufügt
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
title: Wie man ActiveX‑Steuerelemente zu einem Word‑Dokument mit C# hinzufügt
url: /de/java/document-manipulation/how-to-add-activex-controls-to-a-word-document-with-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Wie man ActiveX‑Steuerelemente zu einem Word‑Dokument mit C# hinzufügt

Wenn Sie **how to add activex** zu einer Microsoft‑Word‑Datei benötigen, zeigt Ihnen dieser Leitfaden die genauen Schritte. Sie sehen, wie Sie ein ActiveX‑Steuerelement einfügen, einen Command‑Button hinzufügen und schließlich **save document as docx** ohne die IDE zu verlassen.

Das Hinzufügen eines interaktiven Buttons zu einem Word‑Dokument ist ein häufiges Anliegen, wenn Benutzer Makros oder externe Prozesse direkt aus der Datei heraus auslösen sollen. In den nachfolgenden Abschnitten behandeln wir alles, was Sie benötigen – einschließlich Voraussetzungen, vollständiger Code‑Listing und Tipps zum Umgang mit Sonderfällen.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

* .NET 6.0 oder höher (das Beispiel funktioniert mit .NET Core und .NET Framework)
* Eine Lizenz für **Aspose.Words for .NET** (die kostenlose Testversion reicht für die Evaluierung)
* Visual Studio 2022 oder einen anderen C#‑kompatiblen Editor
* Grundlegende Kenntnisse in C# und dem Word‑Objektmodell

> **Pro‑Tipp:** Installieren Sie das Aspose.Words‑NuGet‑Paket mit `dotnet add package Aspose.Words`, um manuelle DLL‑Verwaltung zu vermeiden.

## Schritt 1: Projekt einrichten und Namespaces importieren

Erstellen Sie eine neue Konsolenanwendung und fügen Sie die erforderlichen `using`‑Direktiven hinzu. Dieser Schritt bereitet die Umgebung für die Arbeit mit Word‑Dokumenten vor.

```csharp
using System;
using Aspose.Words;
using Aspose.Words.Drawing;
using Aspose.Words.Drawing.Charts;   // not required for ActiveX but often handy
using Aspose.Words.Fields;
using Aspose.Words.Saving;
```

Der Namespace `Aspose.Words` stellt die Klassen `Document`, `DocumentBuilder` und `Forms2OleControl` bereit, die wir zum **insert activex control** verwenden werden.

## Schritt 2: Ein leeres Word‑Dokument erstellen

Die erste ausführbare Zeile im Tutorial erzeugt ein neues, leeres Dokumentobjekt. Dieses Objekt repräsentiert die gesamte `.docx`‑Datei im Speicher.

```csharp
// Step 2: Create a new empty document
Document document = new Document();
```

Ein frisches `Document` zu erstellen stellt sicher, dass keine versteckten Formatierungen die später eingefügte ActiveX‑Steuerung beeinträchtigen.

## Schritt 3: Einen DocumentBuilder initialisieren

`DocumentBuilder` ist Aspose.Words’ fluente API zum Einfügen von Inhalten. Die Initialisierung verknüpft den Builder mit dem Dokument, das wir gerade erstellt haben.

```csharp
// Step 3: Initialise a DocumentBuilder for the document
DocumentBuilder builder = new DocumentBuilder(document);
```

Ein Builder ermöglicht es uns, den Cursor zu positionieren, Absätze hinzuzufügen und – am wichtigsten – **add interactive button**‑Elemente einzufügen.

## Schritt 4: Einen ActiveX‑Command‑Button einfügen

Jetzt fügen wir tatsächlich **add command button** – das ActiveX‑Steuerelement, das als anklickbarer Button in Word erscheint. Die Methode `InsertForms2OleControl` gibt ein `Forms2OleControl`‑Objekt zurück, das wir konfigurieren können.

```csharp
// Step 4: Insert a CommandButton ActiveX control into the document
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    Forms2OleControlType.CommandButton);
```

Der Enum‑Wert `Forms2OleControlType.CommandButton` weist Aspose.Words an, einen Standard‑Windows‑Command‑Button zu erstellen. Wenn Sie ein anderes Steuerelement benötigen (z. B. ein Kontrollkästchen), ersetzen Sie den Enum‑Wert entsprechend.

### Warum Forms2OleControl verwenden?

* **Kompatibilität** – ActiveX‑Steuerelemente werden von Microsoft Word unter Windows vollständig unterstützt.
* **Interaktivität** – Benutzer können den Button klicken, um ein Makro auszuführen, eine URL zu öffnen oder ein COM‑Objekt zu starten.
* **Portabilität** – Das Steuerelement wird im `.docx`‑Paket gespeichert, sodass die Datei ein einziges, eigenständiges Dokument bleibt.

## Schritt 5: Die Beschriftung des Buttons festlegen

Ein Button ohne Text ist verwirrend. Die Methode `SetCaption` definiert das Label, das der Endbenutzer sieht.

```csharp
// Step 5: Set the caption that appears on the button
commandButton.SetCaption("Click Me");
```

Sie können auch weitere Eigenschaften wie Größe, Schriftart oder Makronamen anpassen. Für eine schnelle Demo reicht die Beschriftung „Click Me“.

## Schritt 6: Das Dokument als DOCX speichern

Abschließend **save document as docx**. Die `Save`‑Methode schreibt die In‑Memory‑Repräsentation auf die Festplatte und bettet das ActiveX‑Steuerelement in die Datei ein.

```csharp
// Step 6: Save the document containing the ActiveX control
document.Save("ActiveXExample.docx", SaveFormat.Docx);
```

Die Datei `ActiveXExample.docx` enthält nun einen interaktiven Button, der in Microsoft Word (nur Windows) funktioniert. Beim Öffnen der Datei in Word wird ein anklickbarer **add interactive button** angezeigt.

> **Hinweis:** Öffnen Sie die erzeugte Datei auf macOS oder in Office Online, erscheint das ActiveX‑Steuerelement deaktiviert, da diese Plattformen ActiveX nicht unterstützen.

## Vollständiges, ausführbares Beispiel

Alle Teile zusammengefügt, hier ein komplettes Programm, das Sie kopieren, einfügen und ausführen können:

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

### Erwartete Ausgabe

Beim Ausführen des Programms wird Folgendes ausgegeben:

```
Document created successfully: ActiveXExample.docx
```

Wenn Sie `ActiveXExample.docx` in Microsoft Word (Windows) öffnen, sehen Sie einen Button mit der Beschriftung **Click Me**. Das Klicken bewirkt standardmäßig nichts, weil kein Makro zugewiesen ist, aber das Steuerelement ist voll funktionsfähig und kann später an ein VBA‑Makro angebunden werden.

## Häufige Varianten und Sonderfälle

| Szenario | Vorgehensweise |
|----------|----------------|
| **Ein Makro zum Button hinzufügen** | Nach dem Einfügen des Steuerelements das Word‑Objektmodell (`Microsoft.Office.Interop.Word`) verwenden, um über `commandButton.MacroName = "MyMacro"` einen Makronamen zuzuweisen (erfordert COM‑Interop). |
| **Button‑Größe ändern** | `commandButton.SetSize(width, height)` aufrufen, wobei Breite und Höhe in Punkten angegeben werden. |
| **Andere ActiveX‑Typen einfügen** | `Forms2OleControlType.CommandButton` durch `Forms2OleControlType.CheckBox`, `ComboBox` usw. ersetzen. |
| **Zielplattformen außerhalb von Windows** | ActiveX ist Windows‑exklusiv; erwägen Sie die Verwendung von Inhaltssteuerelementen (`InsertContentControl`) für plattformübergreifende Interaktivität. |
| **Mehrere Buttons in einem Dokument** | Schritte 3‑5 für jeden Button wiederholen und den Cursor des Builders nach Bedarf bewegen (`builder.Writeln();`). |

## Pro‑Tipps für eine robuste Implementierung

* **Objekte freigeben** – Packen Sie `Document` und `DocumentBuilder` in `using`‑Blöcke, wenn Sie in einer größeren Anwendung arbeiten, um nicht verwaltete Ressourcen zeitnah freizugeben.
* **Versionskompatibilität** – Aspose.Words 24.10+ unterstützt das Einfügen von ActiveX vollständig. Ältere Versionen benötigen ggf. andere API‑Aufrufe.
* **Testen** – Testen Sie das erzeugte DOCX immer mit der Ziel‑Word‑Version, da Sicherheitseinstellungen ActiveX‑Steuerelemente standardmäßig blockieren können.
* **Sicherheit** – Verteilen Sie das Dokument extern, signieren Sie das Makro (falls vorhanden) und informieren Sie die Nutzer, dass die Datei ActiveX‑Komponenten enthält.

## Fazit

Sie wissen jetzt **how to add activex**‑Steuerelemente zu einem Word‑Dokument mit C#. Das Tutorial behandelte das Erstellen eines Dokuments, **insert activex control**, **add command button**, das Anpassen der Button‑Beschriftung und **save document as docx**. Mit dem vollständigen, ausführbaren Code können Sie interaktive Word‑Dateien für interne Tools, Berichte oder Dateneingabe‑Formulare erstellen.

### Nächste Schritte

* Erkunden Sie **add interactive button**‑Ereignisse, indem Sie ein VBA‑Makro verknüpfen.
* Ersetzen Sie den Command‑Button durch andere ActiveX‑Typen, z. B. **insert activex control** → `Forms2OleControlType.CheckBox`.
* Kombinieren Sie ActiveX‑Steuerelemente mit **Aspose.Words**‑Inhaltssteuerelementen für reichhaltigere Benutzererlebnisse.
* Lesen Sie die Aspose.Words‑Dokumentation zu [Form fields and OLE objects](https://docs.aspose.com/words/net/working-with-forms/) für weiterführende Anpassungen.

Experimentieren Sie gern mit dem Code, passen Sie ihn an Ihren Workflow an und teilen Sie Ihre Ergebnisse in den Kommentaren!

## Was sollten Sie als Nächstes lernen?

Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [How to add an ActiveX control word in Word with C#](/words/english/net/working-with-oleobjects-and-activex/how-to-add-an-activex-control-word-in-word-with-c/)
- [How to add a command button programmatically in a Word document](/words/english/net/working-with-oleobjects-and-activex/how-to-add-a-command-button-programmatically-in-a-word-docum/)
- [Create word document programmatically and add ActiveX button](/words/english/net/working-with-oleobjects-and-activex/create-word-document-programmatically-and-add-activex-button/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}