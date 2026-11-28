---
category: general
date: 2026-11-28
description: Erfahren Sie, wie Sie eine ActiveX‑Befehlsschaltfläche in ein Word‑Dokument
  mit C# einfügen. Fügen Sie die Schaltfläche hinzu, setzen Sie die Beschriftung und
  erzeugen Sie eine interaktive Schaltfläche mit Aspose.Words.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- how to insert activex
- add command button
- set button caption
- generate interactive button
- create word document button
language: de
lastmod: 2026-11-28
og_description: Wie man einen ActiveX‑Befehlsschaltfläche in ein Word‑Dokument mit
  C# einfügt. Folgen Sie der Schritt‑für‑Schritt‑Anleitung, um einen Button hinzuzufügen,
  seine Beschriftung festzulegen und einen interaktiven Button zu erzeugen.
og_image_alt: Screenshot of an ActiveX command button inserted into a Word document
og_title: Wie man eine ActiveX-Schaltfläche in ein Word‑Dokument einfügt (C#) – vollständige
  Anleitung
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
title: Wie man eine ActiveX‑Schaltfläche in ein Word‑Dokument einfügt (C#)
url: /de/net/working-with-oleobjects-and-activex/how-to-insert-activex-button-in-a-word-document-c/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# So fügen Sie eine ActiveX‑Schaltfläche in ein Word‑Dokument ein (C#)

Wenn Sie wissen möchten, **wie man ActiveX**‑Steuerelemente in eine Word‑Datei einfügt, zeigt Ihnen diese Anleitung die genauen Schritte mit Aspose.Words für .NET. Sie **fügen eine Command‑Button‑Schaltfläche hinzu**, **setzen die Beschriftung der Schaltfläche** und **erzeugen eine interaktive Schaltfläche**, die beim Öffnen des Dokuments funktioniert.

Eine interaktive Schaltfläche in einem Word‑Dokument ist nützlich für Formulare, Vorlagen oder jede Situation, in der Endbenutzer ein Makro oder eine externe Aktion auslösen müssen. Die folgenden Abschnitte führen Sie durch jedes Detail, von der Projekt‑Einrichtung bis zum Testen der finalen *.docx*-Datei.

## Voraussetzungen

Bevor Sie beginnen, stellen Sie sicher, dass Sie Folgendes haben:

- .NET 6.0 SDK oder neuer installiert  
- Visual Studio 2022 (oder jede IDE, die C# unterstützt)  
- Eine aktive Aspose.Words‑für‑.NET‑Lizenz (die kostenlose Testversion reicht für die Evaluierung)  
- Grundlegende Kenntnisse in C# und Word‑Dokumentkonzepten  

Keine zusätzlichen NuGet‑Pakete sind über **Aspose.Words** hinaus erforderlich.

## Schritt 1: Aspose.Words in Ihrem Projekt einrichten

1. Erstellen Sie ein neues Konsolen‑Projekt:  

   ```bash
   dotnet new console -n WordActiveXDemo
   cd WordActiveXDemo
   ```

2. Fügen Sie das Aspose.Words‑Paket hinzu:  

   ```bash
   dotnet add package Aspose.Words
   ```

3. Öffnen Sie die erzeugte `Program.cs`‑Datei; Sie schreiben dort den gesamten Code zur Vereinfachung.

> **Pro‑Tipp:** Wenn Sie eine kostenpflichtige Lizenz besitzen, rufen Sie `License license = new License(); license.SetLicense("Aspose.Words.lic");` zu Beginn von `Main` auf, um Evaluierungs‑Wasserzeichen zu vermeiden.

## Schritt 2: Ein neues leeres Dokument erstellen

Der erste Teil von **wie man ActiveX einfügt** besteht darin, ein `Document`‑Objekt zu haben, mit dem Sie arbeiten können.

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

`DocumentBuilder` positioniert den Cursor, fügt Text, Bilder und – wichtig für uns – ActiveX‑Steuerelemente ein.

## Schritt 3: Command‑Button hinzufügen (der Schritt „add command button“)

ActiveX‑Steuerelemente werden über die Methode `InsertForms2OleControl` eingefügt. Hier platzieren wir einen **Command‑Button** an einer bestimmten Stelle auf der Seite.

```csharp
// Define the rectangle where the button will appear (x, y, width, height)
// Units are points; 72 points = 1 inch
RectangleF buttonRect = new RectangleF(100, 100, 120, 30);

// Insert the ActiveX CommandButton control
Forms2OleControl commandButton = builder.InsertForms2OleControl(
    OleControlType.CommandButton,
    buttonRect);
```

Der Enum‑Wert `OleControlType.CommandButton` weist Aspose.Words an, eine Schaltfläche zu erstellen, die Klick‑Ereignisse auslösen kann, wenn das Dokument in Word geöffnet wird.

## Schritt 4: Beschriftung der Schaltfläche setzen (der Schritt „set button caption“)

Eine Schaltfläche ohne Beschriftung ist verwirrend. Verwenden Sie die Eigenschaft `Caption`, um den Text festzulegen, den Benutzer sehen.

```csharp
// Set the visible text on the button
commandButton.Caption = "Click Me!";

// Optional: give the control a meaningful name for later reference
commandButton.Name = "myCmdBtn";
```

Sie können auch andere visuelle Eigenschaften wie `ForeColor`, `BackColor` oder `Font` anpassen. Diese Eigenschaften gehören zur Klasse `Forms2OleControl` und verhalten sich wie Standard‑WinForms‑Steuerelemente.

## Schritt 5: Das Dokument mit der Schaltfläche speichern

Jetzt, wo die Schaltfläche konfiguriert ist, speichern Sie das Dokument auf dem Datenträger.

```csharp
// Choose an output path that exists on your machine
string outputPath = @"C:\Temp\CommandButton.docx";
doc.Save(outputPath);
```

Wenn Sie `CommandButton.docx` in Microsoft Word öffnen, sehen Sie eine anklickbare Schaltfläche mit der Aufschrift **Click Me!**. Wenn die Makro‑Sicherheit dies zulässt, löst ein Klick auf die Schaltfläche die Standard‑Aktion aus (die Sie später einem VBA‑Makro zuweisen können).

## Schritt 6: Interaktive Schaltfläche erzeugen – Ergebnis testen

Um zu bestätigen, dass die Schaltfläche wirklich interaktiv ist:

1. Öffnen Sie die gespeicherte Datei in Microsoft Word.  
2. Wenn der **Design‑Modus** deaktiviert ist, sehen Sie eine normale Schaltfläche, die angeklickt werden kann.  
3. Wechseln Sie in den **Design‑Modus** (Entwicklertools → Design‑Modus), um ihre Eigenschaften zu bearbeiten oder ein Makro zuzuweisen.

> **Warum das funktioniert:** Das ActiveX‑Steuerelement wird als OLE‑Objekt im *.docx*-Paket gespeichert. Word interpretiert die OLE‑Daten und rendert das Steuerelement zur Laufzeit, wodurch ein lebendes, interaktives UI‑Element entsteht.

## Häufige Stolperfallen beim Einfügen von ActiveX

| Symptom | Ursache | Lösung |
|---------|---------|--------|
| Button erscheint nicht in Word | Rechteckkoordinaten liegen außerhalb der Seitenränder | Verwenden Sie `builder.PageSetup`, um Seitenabmessungen abzurufen und das Rechteck innerhalb dieser zu halten |
| Beschriftung ist leer | `Caption`‑Eigenschaft nach dem Speichern des Dokuments gesetzt | Setzen Sie `Caption` **vor** dem Aufruf von `doc.Save` |
| Sicherheitswarnung beim Öffnen | Word‑Makro/ActiveX‑Sicherheitseinstellungen | Weisen Sie Benutzer an, ActiveX‑Steuerelemente für den Speicherort des Dokuments zu aktivieren, oder signieren Sie das Dokument digital |
| Steuerung wirkt verzerrt | Falsches Breiten‑/Höhen‑Verhältnis | Passen Sie die Werte von `RectangleF` an, um ein korrektes Seitenverhältnis zu erhalten (z. B. 120 × 30 Punkte) |

## Vollständiger Quellcode – Word‑Dokument‑Button in einer Datei erstellen

Unten finden Sie das vollständige, ausführbare Programm, das **wie man ActiveX einfügt**, **einen Command‑Button hinzufügt**, **die Beschriftung setzt** und **eine interaktive Schaltfläche erzeugt**. Speichern Sie es als `Program.cs` und führen Sie `dotnet run` aus.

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

**Erwartete Ausgabe:** Nach dem Ausführen des Programms gibt die Konsole den Dateipfad aus, und das Öffnen des erzeugten `CommandButton.docx` zeigt eine Schaltfläche mit der Aufschrift **Click Me!**, positioniert 100 pt vom linken und oberen Rand der Seite.

## Lösung erweitern – nächste Schritte

Jetzt, wo Sie **wie man ActiveX einfügt** kennen und ein funktionierendes **Create Word Document Button**‑Beispiel haben, können Sie Folgendes erkunden:

- **Ein VBA‑Makro** der Schaltfläche zuweisen (`commandButton.OnClick = "MyMacro"` über den Makro‑Editor von Word)  
- **Weitere ActiveX‑Steuerelemente** wie `CheckBox`, `ComboBox` oder `TextBox` hinzufügen (Enum `OleControlType` ändern)  
- **Die Schaltfläche stylen**  

## Was sollten Sie als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Wie man eine ActiveX‑Schaltfläche in ein Word‑Dokument mit Aspose.Words einfügt](/words/english/net/working-with-oleobjects-and-activex/how-to-add-activex-button-in-a-word-document-with-aspose-wor/)
- [Word‑Dokument mit ActiveX‑Button erstellen – C#‑Leitfaden](/words/english/net/working-with-oleobjects-and-activex/create-word-document-with-activex-button-c-guide/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}