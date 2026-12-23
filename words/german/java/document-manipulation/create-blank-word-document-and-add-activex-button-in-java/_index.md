---
category: general
date: 2026-12-20
description: Erstellen Sie ein leeres Word‑Dokument in Java mit Aspose.Words und lernen
  Sie, wie Sie eine ActiveX‑Befehlsschaltfläche einfügen, die Abmessungen der Schaltfläche
  festlegen und die Datei speichern.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- create blank word document
- create word document java
- how to set button dimensions
- how to insert activex button
- insert command button word
language: de
lastmod: 2026-12-20
og_description: Erstellen Sie ein leeres Word‑Dokument in Java mit Aspose.Words, fügen
  Sie anschließend einen ActiveX‑Befehlsschalter ein, legen Sie dessen Abmessungen
  fest und speichern Sie das Ergebnis.
og_image_alt: Blank Word document with an inserted ActiveX command button created
  using Java
og_title: Erstelle ein leeres Word‑Dokument und füge in Java einen ActiveX‑Button
  hinzu
schemas:
- author: Aspose
  dateModified: '2026-12-20'
  description: Create blank Word document in Java with Aspose.Words and learn how
    to insert an ActiveX command button, set button dimensions, and save the file.
  headline: Create blank Word document and add ActiveX button in Java
  type: TechArticle
tags:
- Aspose.Words
- Java
- ActiveX
- Word automation
title: Create blank Word document and add ActiveX button in Java
url: /de/java/document-manipulation/create-blank-word-document-and-add-activex-button-in-java/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Erstelle ein leeres Word‑Dokument und füge einen ActiveX‑Button in Java hinzu

Wenn Sie **ein leeres Word‑Dokument** in Java erstellen möchten, zeigt Ihnen diese Anleitung, wie das mit Aspose.Words funktioniert. Sie lernen außerdem **wie man einen ActiveX‑Button einfügt**, seine Größe konfiguriert und die fertige Datei speichert. Die Schritte funktionieren mit jeder aktuellen JDK und der kostenlosen Aspose.Words for Java‑Testversion.

Ein Word‑Datei programmgesteuert zu erzeugen erspart manuelles Formatieren und ermöglicht die automatisierte Berichtserstellung. Am Ende dieses Tutorials besitzen Sie eine `.docx`‑Datei, die einen ActiveX‑Befehlsknopf mit der Beschriftung „Click Me“ enthält.

## Voraussetzungen

- Java 17 oder neuer installiert
- Maven oder Gradle für das Abhängigkeitsmanagement
- Eine Aspose.Words for Java‑Lizenz (oder die Evaluierungs‑Version)  
  ```xml
  <!-- Maven dependency -->
  <dependency>
      <groupId>com.aspose</groupId>
      <artifactId>aspose-words</artifactId>
      <version>24.10</version>
  </dependency>
  ```
- Grundkenntnisse in der Java‑Programmierung

> **Pro‑Tipp:** Beim ersten Ausführen des Beispiels schreibt Aspose.Words eine temporäre Lizenzdatei. Platzieren Sie diese Datei neben Ihrem kompilierten JAR, um Evaluierungs‑Warnungen zu vermeiden.

## Leeres Word‑Dokument mit Aspose.Words erstellen

Der erste Schritt besteht darin, ein `Document`‑Objekt zu instanziieren. Ein leeres `Document` repräsentiert eine brandneue Word‑Datei, die keine Absätze, Tabellen oder andere Elemente enthält.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // Step 1: Create a new blank document and a DocumentBuilder to work with it
        Document doc = new Document();               // creates a blank .docx
        DocumentBuilder builder = new DocumentBuilder(doc);
```

`DocumentBuilder` stellt eine fluente API zum Hinzufügen von Inhalten, Einfügen von Steuerelementen und Navigieren im Dokumentbaum bereit. Zu diesem Zeitpunkt befindet sich die Datei noch im Speicher; es wurde noch nichts auf die Festplatte geschrieben.

## Wie man einen ActiveX‑Button in das Word‑Dokument einfügt

Aspose.Words stellt die Klasse `Forms2OleControl` bereit, um mit legacy ActiveX‑Steuerelementen zu arbeiten. Der folgende Aufruf erstellt ein **CommandButton**‑Steuerelement und positioniert den Cursor an der Einfüge‑Stelle.

```java
        // Step 2: Insert a CommandButton ActiveX control into the document
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);
```

Die Methode `insertForms2OleControl` gibt ein Handle zurück, das Sie konfigurieren können, bevor das Dokument gespeichert wird. Das ist der Kern von **wie man einen ActiveX‑Button in eine Word‑Datei mit Java einfügt**.

## Wie man die Button‑Abmessungen festlegt

Ein zu kleiner oder falsch ausgerichteter Button wirkt unprofessionell. Sie können Breite, Höhe und Koordinaten über die Eigenschaften des Steuerelements anpassen.

```java
        // Step 3: Configure the button's size and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin
```

Diese vier Zeilen beantworten **wie man Button‑Abmessungen zuverlässig festlegt**. Die Werte werden in Punkten angegeben (1 pt = 1/72 Zoll), was dem internen Messsystem von Word entspricht.

## Beschriftung des Buttons festlegen

Der Text, der auf dem Button erscheint, wird über die Eigenschaft `Caption` gesteuert. Eine klare Beschriftung verbessert die Benutzerfreundlichkeit.

```java
        // Step 4: Set the caption that appears on the button
        commandBtn.setCaption("Click Me");
```

Sie können `"Click Me"` durch jede beliebige Zeichenkette ersetzen, die zu Ihrer Anwendung passt, z. B. `"Submit"` oder `"Generate Report"`.

## Word‑Datei speichern und prüfen

Zum Schluss das Dokument auf die Festplatte schreiben. Die Datei enthält die leere Seite und den neu eingefügten ActiveX‑Button.

```java
        // Step 5: Save the document with the inserted button
        doc.save("output/CommandButton.docx");
    }
}
```

Nach dem Ausführen des Programms öffnen Sie `output/CommandButton.docx` in Microsoft Word. Sie sollten eine einzelne Seite mit einem Button an den von Ihnen angegebenen Koordinaten sehen. Ein Klick auf den Button in Word löst das Standard‑ActiveX‑Verhalten aus (was normalerweise nichts tut, sofern Sie kein Makro anhängen).

### Erwartete Ausgabe

- Eine Datei namens `CommandButton.docx` im Ordner `output`.
- Das Dokument enthält eine leere Seite.
- Ein ActiveX **CommandButton** wird bei (100 pt, 150 pt) mit einer Größe von 120 pt × 30 pt und der Beschriftung „Click Me“ angezeigt.

## Vollständiges, ausführbares Beispiel

Unten finden Sie die komplette Quellcodedatei, die Sie in Ihre IDE kopieren können. Alle erforderlichen Importe sind enthalten, und der Code folgt der oben beschriebenen Schritt‑für‑Schritt‑Struktur.

```java
import com.aspose.words.*;

public class InsertCommandButtonDemo {
    public static void main(String[] args) throws Exception {
        // 1. Create a new blank document
        Document doc = new Document();
        DocumentBuilder builder = new DocumentBuilder(doc);

        // 2. Insert an ActiveX CommandButton control
        Forms2OleControl commandBtn = builder.insertForms2OleControl(
                Forms2OleControlType.COMMAND_BUTTON);

        // 3. Set button dimensions and position
        commandBtn.setWidth(120);   // width in points
        commandBtn.setHeight(30);   // height in points
        commandBtn.setLeft(100);    // distance from left margin
        commandBtn.setTop(150);     // distance from top margin

        // 4. Define the button caption
        commandBtn.setCaption("Click Me");

        // 5. Save the document
        doc.save("output/CommandButton.docx");
    }
}
```

## Häufige Fragen und Sonderfälle

| Frage | Antwort |
|----------|--------|
| **Funktioniert der Button in allen Word‑Versionen?** | Der CommandButton ist ein legacy ActiveX‑Steuerelement, das von Desktop‑Versionen von Word unter Windows unterstützt wird. Er erscheint nicht in Word für macOS oder Word Online. |
| **Kann ich programmgesteuert einen Klick‑Handler‑Makro hinzufügen?** | Aspose.Words bettet keinen VBA‑Code ein. Sie müssen ein Makro manuell oder über das Word‑Objektmodell hinzufügen, nachdem das Dokument erzeugt wurde. |
| **Was, wenn ich einen anderen Steuertyp benötige?** | Ersetzen Sie `Forms2OleControlType.COMMAND_BUTTON` durch einen anderen Enum‑Wert, z. B. `CHECK_BOX` oder `OPTION_BUTTON`. |
| **Wie ändere ich die Schriftart oder Farbe des Buttons?** | Verwenden Sie die Methoden `setFontName`, `setFontSize` und `setForeColor` am `Forms2OleControl`‑Objekt. |
| **Gibt es eine Möglichkeit, den Button in ein bestehendes Dokument einzufügen?** | Laden Sie die vorhandene Datei mit `new Document("Existing.docx")` und führen Sie dann dieselben Einfügeschritte aus. |

## Nächste Schritte

- Erkunden Sie **create word document java**‑Techniken zum Hinzufügen von Tabellen, Bildern und formatiertem Text.
- Kombinieren Sie den Button mit einem VBA‑Makro, um benutzerdefinierte Aktionen beim Klicken auszuführen.
- Nutzen Sie Aspose.Words’ Mail‑Merge‑Funktion, um personalisierte Briefe zu erzeugen, die ActiveX‑Steuerelemente enthalten.
- Für plattformübergreifende Lösungen sollten Sie Content Controls (`StructuredDocumentTag`) anstelle von ActiveX in Betracht ziehen, da diese im Word‑Web unterstützt werden.

---

Durch das Befolgen dieses Tutorials wissen Sie jetzt, wie man **ein leeres Word‑Dokument erstellt**, **einen ActiveX‑Befehlsknopf einfügt** und **die Button‑Abmessungen** mit Java festlegt. Der Ansatz funktioniert mit jeder aktuellen JDK und gibt Ihnen volle programmgesteuerte Kontrolle über Word‑Dateien, wodurch die automatisierte Dokumentenerstellung für Berichte, Formulare und interaktive Vorlagen ermöglicht wird.


## Was solltest du als Nächstes lernen?


Die folgenden Tutorials behandeln eng verwandte Themen, die auf den in diesem Leitfaden gezeigten Techniken aufbauen. Jede Ressource enthält vollständige, funktionierende Code‑Beispiele mit Schritt‑für‑Schritt‑Erklärungen, um Ihnen zu helfen, weitere API‑Funktionen zu meistern und alternative Implementierungsansätze in Ihren eigenen Projekten zu erkunden.

- [Erstelle ein leeres Word‑Dokument und füge einen ActiveX‑Button hinzu (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)
- [Wie man einen CommandButton in ein Word‑Dokument mit Java einfügt](/words/english/java/using-document-elements/how-to-insert-command-button-in-a-word-document-using-java/)
- [Wie man ein leeres Word‑Dokument mit Aspose.Words for Java erstellt](/words/english/java/document-manipulation/how-to-create-blank-word-document-with-aspose-words-for-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}