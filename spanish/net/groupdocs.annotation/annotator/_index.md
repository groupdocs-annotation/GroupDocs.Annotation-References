---
title: "Clase Annotator"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "GroupDocs.Annotation.Annotator class. La clase Annotator es el componente central de la API GroupDocs.Annotation diseñada para gestionar y facilitar el proceso de anotación de documentos en varios formatos. Ofrece una interfaz simplificada para aplicar diversos tipos de anotaciones, convirtiéndola en la herramienta principal para integrar la funcionalidad de anotación"
type: docs
weight: 10
url: /es/net/groupdocs.annotation/annotator/
---
## Annotator class

La clase 'Annotator' es el componente central de la API GroupDocs.Annotation, diseñada para gestionar y facilitar el proceso de anotación de documentos en varios formatos. Ofrece una interfaz simplificada para aplicar diversos tipos de anotaciones, convirtiéndose en la herramienta principal para integrar la funcionalidad de anotación.

```csharp
public class Annotator : IDisposable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Inicializar la clase annotator que acepta flujo de documento |
| [Annotator](annotator/#constructor_4)(string) | Inicializar la clase annotator que acepta ruta de documento |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Inicializar la clase annotator que acepta flujo de documento y configuraciones |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Inicializar la clase annotator que acepta flujo de documento y opciones |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Inicializar la clase annotator que acepta ruta de documento y configuraciones |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Inicializar la clase annotator que acepta ruta de documento y opciones |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Inicializar la clase annotator que acepta flujo de documento, opciones y configuraciones |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Inicializar la clase annotator que acepta ruta de documento, opciones y configuraciones |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Contiene diversa información sobre el documento cargado |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Cantidad de páginas procesadas |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Especifica el ángulo de rotación del documento |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Añade una anotación al documento |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Añade una colección de anotaciones a un documento. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Liberar |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Exportar anotaciones desde un archivo XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Obtiene colecciones de anotaciones del documento. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Obtiene la colección de anotaciones del documento por tipo de anotación. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Obtener anotaciones de versiones. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Obtener versiones. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Importar anotaciones del documento a un archivo XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Elimina la anotación del documento. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Elimina la anotación de la lista de anotaciones por Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Elimina una colección de anotaciones del documento. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Elimina una colección de anotaciones del documento por los IDs de anotación proporcionados. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Guarda el documento después de añadir, actualizar o eliminar anotaciones. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Actualiza la anotación del documento por id. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Actualiza la colección de anotaciones del documento sobrescribiendo la lista anterior con una nueva |

## Observaciones

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Ver también

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


