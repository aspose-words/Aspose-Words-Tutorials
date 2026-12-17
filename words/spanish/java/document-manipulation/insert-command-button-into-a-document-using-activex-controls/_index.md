---
category: general
date: 2026-12-01
description: Insertar botón de comando en un documento con ActiveX. Aprende cómo agregar
  un botón interactivo, establecer el texto del botón y añadir el control ActiveX
  en unos pocos pasos.
draft: false
images:
- PLACEHOLDER_URL/og-image.png
keywords:
- insert command button
- add interactive button
- set button text
- how to add button
- add activex control
language: es
lastmod: 2026-12-01
og_description: Insertar botón de comando usando controles ActiveX. Esta guía muestra
  cómo agregar un botón interactivo, establecer el texto del botón y añadir un control
  ActiveX rápidamente.
og_image_alt: Diagram of a document with an inserted command button
og_title: Insertar botón de comando con ActiveX – guía paso a paso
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
title: Insertar botón de comando en un documento usando controles ActiveX
url: /es/java/document-manipulation/insert-command-button-into-a-document-using-activex-controls/
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Insertar botón de comando en un documento usando controles ActiveX

Si necesitas **insertar botón de comando** en un documento, este tutorial muestra el proceso completo. Verás cómo agregar un botón interactivo, establecer su leyenda y incrustar el control ActiveX con solo unas pocas líneas de código.

Muchos desarrolladores se preguntan **cómo agregar botón** objetos a un diseño estilo Word sin abrir la interfaz completa. Al final de esta guía tendrás un fragmento reutilizable que funciona con cualquier biblioteca constructora compatible con OLE, y comprenderás los inconvenientes de dimensionado, posicionamiento y manejo de la leyenda.

## Requisitos previos

Antes de comenzar, asegúrate de tener:

* Un proyecto .NET que apunte a .NET 6 o posterior (el código también funciona en .NET Framework 4.8).  
* Una referencia a la biblioteca de construcción de documentos que expone `builder.insertForms2OleControl`.  
* Familiaridad básica con C# y conceptos OLE/ActiveX.

No se requieren paquetes NuGet adicionales más allá de la propia biblioteca constructora.

## Insertar botón de comando con el constructor de documentos

El primer paso es llamar al método `insertForms2OleControl` del constructor. Este método crea un control OLE de tipo **CommandButton** y devuelve una instancia de `Forms2OleControl` que puedes configurar más adelante.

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

**Por qué esto funciona:**  
`InsertForms2OleControl` registra el control como un objeto OLE, que el documento anfitrión trata como cualquier otro elemento incrustado. El método devuelve un contenedor fuertemente tipado (`Forms2OleControl`) que expone propiedades como `Caption`, `Enabled` y ganchos de eventos.

## Agregar botón interactivo al diseño

Una vez que el control existe en el documento, puede que desees hacerlo visualmente distintivo o adjuntar comportamiento UI adicional. El constructor típicamente proporciona métodos para establecer propiedades directamente en el objeto devuelto.

```csharp
// Enable the button and set a tooltip (optional)
commandButton.Enabled = true;
commandButton.ToolTip = "Press to run a macro";
```

**Consejo profesional:** Cuando planeas distribuir el documento a usuarios que pueden tener diferentes configuraciones de DPI de pantalla, prefiere unidades en puntos (como se muestra) en lugar de valores en píxeles. Esto garantiza que el botón se escale correctamente en todos los dispositivos.

## Establecer texto del botón (leyenda)

Uno de los requisitos más comunes es **establecer el texto del botón** para que los usuarios sepan qué hace el control. La propiedad `Caption` controla la etiqueta visible en el CommandButton.

```csharp
// Step 2: Set the button's caption text
commandButton.Caption = "Click Me";
```

Si más adelante necesitas cambiar la leyenda según condiciones de tiempo de ejecución, simplemente asigna una nueva cadena a `Caption`. El cambio se persiste en el flujo OLE, por lo que el documento refleja el nuevo texto la próxima vez que se abra.

## Agregar control ActiveX – consideraciones finales

Al **agregar control activex** objetos, ten en cuenta lo siguiente:

| Consideración                | Recomendación                                            |
|------------------------------|----------------------------------------------------------|
| Configuración de seguridad   | Asegúrate de que la aplicación anfitriona confíe en el control ActiveX. |
| Compatibilidad               | Prueba en la versión más baja de Office que planeas soportar. |
| Manejo de eventos            | La mayoría de los constructores te permiten enlazar eventos VBA o .NET después de la inserción. |
| Serialización                | Guarda el documento después de cada modificación para evitar pérdida de datos. |

A continuación se muestra una versión compacta que combina todos los pasos en un solo método que puedes reutilizar en todo tu proyecto:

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

**Cómo agregar botón** usando el asistente:

```csharp
var builder = new DocumentBuilder();
var myButton = InsertCommandButton(builder, caption: "Submit");
Console.WriteLine($"Added button with caption: {myButton.Caption}");
```

Ejecutar el programa crea un documento que contiene un CommandButton totalmente funcional listo para la interacción del usuario.

## Resultado esperado

Al abrir el documento generado en un host compatible (p.ej., Microsoft Word), deberías ver:

* Un botón rectangular posicionado a 200 pt del borde izquierdo y 100 pt del borde superior.  
* El tamaño del botón es 150 pt × 50 pt.  
* La etiqueta muestra **Click Me** (o la leyenda que hayas proporcionado).  

Al hacer clic en el botón se activará su acción predeterminada (normalmente un marcador de macro) a menos que adjuntes código de evento personalizado.

## Errores comunes y cómo evitarlos

| Síntoma                              | Causa                              | Solución |
|--------------------------------------|------------------------------------|----------|
| El botón aparece como una caja en blanco       | La aplicación anfitriona bloquea ActiveX   | Ajusta la configuración de seguridad o firma el control. |
| La leyenda no se muestra                | Propiedad incorrecta (`Text` vs `Caption`) | Usa `Caption` para controles CommandButton. |
| El botón está desalineado                  | Mezcla de unidades píxel y punto       | Mantente en puntos; el constructor espera puntos. |

## Próximos pasos

* **Agregar acciones de botón interactivo** vinculando el control a una macro VBA o a un manejador de eventos .NET.  
* Explorar otros controles ActiveX (p.ej., `CheckBox`, `ComboBox`) usando el mismo patrón `InsertForms2OleControl`.  
* Si necesitas **agregar botón interactivo** en varias páginas, encapsula la lógica de inserción en una clase de utilidad como se muestra arriba.

---

### Conclusión

Ahora sabes cómo **insertar botón de comando** en un documento, **agregar características de botón interactivo**, **establecer el texto del botón**, y agregar correctamente **control activex** usando un fragmento sencillo de C#. Experimenta con diferentes tamaños, leyendas y vinculaciones de eventos para adaptar el botón al flujo de trabajo de tu aplicación.

¡Feliz codificación, y siéntete libre de compartir tus variaciones en los comentarios!

## ¿Qué deberías aprender a continuación?

Los siguientes tutoriales cubren temas estrechamente relacionados que se basan en las técnicas demostradas en esta guía. Cada recurso incluye ejemplos de código completos y funcionales con explicaciones paso a paso para ayudarte a dominar características adicionales de la API y explorar enfoques de implementación alternativos en tus propios proyectos.

- [Cómo insertar botón ActiveX en Word – Establecer leyenda del botón](/words/english/java/using-document-elements/how-to-insert-activex-button-in-word-set-button-caption/)
- [Cómo establecer la posición del botón en un documento Word con Java](/words/english/java/using-document-elements/how-to-set-button-position-in-a-word-document-with-java/)
- [Crear un documento Word en blanco y agregar un botón ActiveX (Java)](/words/english/java/using-document-elements/create-a-blank-word-document-and-add-an-activex-button-java/)

{{< /blocks/products/pf/tutorial-page-section >}}
{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}
{{< blocks/products/products-backtop-button >}}