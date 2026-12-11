---
title: "Annotator"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Representa la clase principal que controla el proceso de anotación de documentos."
type: docs
weight: 10
url: /es/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Representa la clase principal que controla el proceso de anotación de documentos.
## Constructores

| Constructor | Descripción |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Inicializar la clase anotador que acepta la ruta del documento |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Inicializar la clase anotador que acepta la ruta del documento |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Inicializar la clase anotador que acepta la ruta del documento |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inicializar la clase anotador que acepta la ruta del documento |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Inicializar la clase anotador que acepta el flujo del documento |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Inicializar la clase anotador que acepta el flujo del documento |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Inicializar la clase anotador que acepta el flujo del documento |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inicializar la clase anotador que acepta el flujo inputStream |
## Métodos

| Método | Descripción |
| --- | --- |
| [getDocument()](#getDocument--) | Documento |
| [getRotation()](#getRotation--) | Rotación del documento |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotación del documento |
| [getProcessPages()](#getProcessPages--) | Páginas del documento |
| [setProcessPages(int value)](#setProcessPages-int-) | Páginas del documento |
| [save()](#save--) | Guarda el documento después de agregar, actualizar o eliminar anotaciones. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Guarda el documento después de agregar, actualizar o eliminar anotaciones. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Guarda el documento después de agregar, actualizar o eliminar anotaciones. |
| [save(String filePath)](#save-java.lang.String-) | Guarda el documento después de agregar, actualizar o eliminar anotaciones. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Guarda outputStream después de agregar, actualizar o eliminar anotaciones. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Guarda el documento después de agregar, actualizar o eliminar anotaciones. |
| [dispose()](#dispose--) | Liberar |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Agrega anotación al documento |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Agrega una colección de anotaciones a un documento. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Actualiza la anotación del documento. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Actualiza la colección de anotaciones del documento. |
| [remove(int annotationId)](#remove-int-) | Elimina la anotación del documento por Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Elimina la anotación del documento. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Elimina una colección de anotaciones del documento por los IDs de anotación proporcionados. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Elimina una colección de anotaciones del documento por los IDs de anotación proporcionados. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Elimina una colección de anotaciones del documento. |
| [get()](#get--) | Obtiene colecciones de anotaciones del documento. |
| [getVersionsList()](#getVersionsList--) | Obtener versiones. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Obtener anotaciones de versiones. |
| [get(int type)](#get-int-) | Obtiene una colección de anotaciones del documento por tipo de anotación. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importa anotaciones del documento a un archivo XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Exporta anotaciones del documento XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Inicializar la clase anotador que acepta la ruta del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | filePath | java.lang.String | Ruta del archivo |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Inicializar la clase anotador que acepta la ruta del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filePath | java.lang.String | Ruta del archivo |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opciones de carga |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(String filePath, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, AnnotatorSettings settings)
```


Inicializar la clase anotador que acepta la ruta del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filePath | java.lang.String | Ruta del archivo |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Configuración del anotador |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inicializar la clase anotador que acepta la ruta del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filePath | java.lang.String | Ruta del archivo |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opciones de carga |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Configuración del anotador |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream) {#Annotator-java.io.InputStream-}
```
public Annotator(InputStream inputStream)
```


Inicializar la clase anotador que acepta el flujo del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Flujo del documento |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Inicializar la clase anotador que acepta el flujo del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flujo del documento |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opciones de carga |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### Annotator(InputStream inputStream, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, AnnotatorSettings settings)
```


Inicializar la clase anotador que acepta el flujo del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flujo del documento |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Configuración del anotador |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inicializar la clase anotador que acepta el flujo inputStream

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flujo del documento |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opciones de carga |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Configuración del anotador |

--------------------

 **Learn more** 

 *  
 *  
 *  
 *   |

### getDocument() {#getDocument--}
```
public final Document getDocument()
```


Documento

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Rotación del documento

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotación del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Páginas del documento

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Páginas del documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| valor | int |  |

### save() {#save--}
```
public final void save()
```


Guarda el documento después de agregar, actualizar o eliminar anotaciones.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Guarda el documento después de agregar, actualizar o eliminar anotaciones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Las opciones de guardado. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Guarda el documento después de agregar, actualizar o eliminar anotaciones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | document | java.io.OutputStream | El flujo de salida. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Guarda el documento después de agregar, actualizar o eliminar anotaciones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | filePath | java.lang.String | La ruta del archivo de salida. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Guarda outputStream después de agregar, actualizar o eliminar anotaciones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| outputStream | java.io.OutputStream | El flujo de salida. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Las opciones de guardado. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Guarda el documento después de agregar, actualizar o eliminar anotaciones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| filePath | java.lang.String | La ruta del archivo de salida. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Las opciones de guardado. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Liberar

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Agrega anotación al documento

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | La anotación a agregar. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Agrega una colección de anotaciones a un documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | La lista de anotaciones a agregar. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Actualiza la anotación del documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | La anotación a actualizar (se debe proporcionar el Id). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Actualiza la colección de anotaciones del documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | La lista de anotaciones que se establecerá. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Elimina la anotación del documento por Id.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotationId | int | El id de la anotación que debe eliminarse. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Elimina la anotación del documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anotación que debe eliminarse. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Elimina una colección de anotaciones del documento por los IDs de anotación proporcionados.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | El id de la anotación que debe eliminarse. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Elimina una colección de anotaciones del documento por los IDs de anotación proporcionados.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | El id de la anotación que debe eliminarse. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Elimina una colección de anotaciones del documento.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Las anotaciones que deben eliminarse. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Obtiene colecciones de anotaciones del documento.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La lista de anotaciones.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Obtener versiones.

**Returns:**
java.util.List<java.lang.Object> - La lista de versiones.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Obtener anotaciones de versiones.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| version | java.lang.Object | La Key de versiones que deseas devolver |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La lista de anotaciones de versiones específicas. Si es nulo devolverá la última.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Obtiene una colección de anotaciones del documento por tipo de anotación.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | tipo | int | El tipo de anotaciones que debe devolverse. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La lista de anotaciones por tipo.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importa anotaciones del documento a un archivo XML.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | outputPath | java.lang.String | La ruta del archivo de salida. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Exporta anotaciones del documento XML.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
|  | filePath | java.lang.String | La ruta del archivo de entrada. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




