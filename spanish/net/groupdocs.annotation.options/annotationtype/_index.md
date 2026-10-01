---
title: "Enumeración AnnotationType"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Enumeración GroupDocs.Annotation.Options.AnnotationType. Enumeración que describe los tipos de anotación compatibles con GroupDocs.Annotation para .NET"
type: docs
weight: 990
url: /es/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Enumeración que describe los tipos de anotación compatibles con GroupDocs.Annotation para .NET.

```csharp
[Flags]
public enum AnnotationType
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| None | `0` | Valor predeterminado |
| Area | `2` | El tipo de anotación de área que resalta una zona rectangular dentro de la página del documento |
| Arrow | `4` | El tipo de anotación que dibuja una flecha en la página del documento |
| Distance | `8` | El tipo de anotación que mide la distancia entre elementos de una página del documento |
| Ellipse | `10` | La anotación de forma elíptica que marca partes del contenido del documento |
| Link | `20` | El tipo de anotación que representa un hipervínculo a un recurso remoto |
| Point | `40` | El tipo de anotación de punto que fija un comentario en cualquier lugar dentro de la página del documento |
| Polyline | `80` | El tipo de anotación de polilínea que permite agregar formas de dibujo y líneas a mano alzada a una página del documento |
| ResourcesRedaction | `100` | El tipo de anotación que oculta contenido textual detrás de un rectángulo negro |
| TextField | `200` | El tipo de anotación de campo de texto representa un comentario textual dentro de un marco coloreado |
| TextHighlight | `400` | El tipo de anotación que resalta y comenta el texto seleccionado |
| TextRedaction | `800` | El tipo de anotación que rellena parte del texto seleccionado con un rectángulo negro. |
| TextReplacement | `1000` | El tipo de anotación que reemplaza el texto original con otro fragmento de texto proporcionado |
| TextStrikeout | `2000` | El tipo de anotación que marca un fragmento de texto con estilo tachado |
| TextUnderline | `4000` | El tipo de anotación que marca texto con estilo subrayado |
| Watermark | `8000` | El tipo de anotación que agrega una marca de agua textual sobre la página del documento |
| Image | `10000` | El tipo de anotación que agrega una superposición de imagen sobre el contenido de la página del documento |
| Dropdown | `20000` | El tipo de componente que agrega un componente desplegable para documentos pdf **only** |
| Checkbox | `21000` | El tipo de anotación que agrega una casilla de verificación para documentos pdf |
| Button | `22000` | El tipo de anotación que agrega un botón para documentos pdf |
| TextSquiggly | `2500` | El tipo de anotación que agrega una línea ondulada y comenta el texto seleccionado |
| SearchText | `2700` | El tipo de anotación que busca fragmentos de texto en el documento |
| All | `7FFFFFFF` | Todos |

## Observaciones

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Ver también

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


