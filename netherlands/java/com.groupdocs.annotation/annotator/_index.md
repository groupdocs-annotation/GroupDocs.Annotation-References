---
title: "Annotator"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Vertegenwoordigt de hoofdklasse die het documentannotatieproces beheert."
type: docs
weight: 10
url: /nl/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Vertegenwoordigt de hoofdklasse die het documentannotatieproces beheert.
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Initialiseer annotatorklasse die een documentpad accepteert |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Initialiseer annotatorklasse die een documentpad accepteert |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Initialiseer annotatorklasse die een documentpad accepteert |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialiseer annotatorklasse die een documentpad accepteert |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Initialiseer annotatorklasse die een documentstroom accepteert |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Initialiseer annotatorklasse die een documentstroom accepteert |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Initialiseer annotatorklasse die een documentstroom accepteert |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialiseer annotatorklasse die een inputStream-stroom accepteert |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [getDocument()](#getDocument--) | Document |
| [getRotation()](#getRotation--) | Documentrotatie |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Documentrotatie |
| [getProcessPages()](#getProcessPages--) | Documentpagina's |
| [setProcessPages(int value)](#setProcessPages-int-) | Documentpagina's |
| [save()](#save--) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [save(String filePath)](#save-java.lang.String-) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Slaat outputStream op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [dispose()](#dispose--) | Dispose |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Voegt annotatie toe aan document |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Voegt een collectie annotaties toe aan een document. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Werkt documentannotatie bij. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Werkt collectie documentannotaties bij. |
| [remove(int annotationId)](#remove-int-) | Verwijdert annotatie uit document op basis van Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Verwijdert annotatie uit document. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Verwijdert collectie annotaties uit document op basis van opgegeven annotatie‑ids. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Verwijdert collectie annotaties uit document op basis van opgegeven annotatie‑ids. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Verwijdert collectie annotaties uit document. |
| [get()](#get--) | Haalt collecties van documentannotaties op. |
| [getVersionsList()](#getVersionsList--) | Haalt versies op. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Haalt annotaties op uit versies. |
| [get(int type)](#get-int-) | Haalt collectie documentannotaties op op annotatietype. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importeer annotaties van document naar XML‑bestand. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Exporteer annotaties uit XML‑document. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Initialiseer annotatorklasse die een documentpad accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | filePath | java.lang.String | Bestandspad |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Initialiseer annotatorklasse die een documentpad accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filePath | java.lang.String | Bestandspad |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laadopties |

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


Initialiseer annotatorklasse die een documentpad accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filePath | java.lang.String | Bestandspad |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator‑instellingen |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialiseer annotatorklasse die een documentpad accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filePath | java.lang.String | Bestandspad |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laadopties |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator‑instellingen |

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


Initialiseer annotatorklasse die een documentstroom accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Documentstroom |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Initialiseer annotatorklasse die een documentstroom accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| inputStream | java.io.InputStream | Documentstroom |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laadopties |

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


Initialiseer annotatorklasse die een documentstroom accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| inputStream | java.io.InputStream | Documentstroom |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator‑instellingen |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialiseer annotatorklasse die een inputStream-stroom accepteert

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| inputStream | java.io.InputStream | Documentstroom |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laadopties |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator‑instellingen |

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


Document

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Documentrotatie

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Documentrotatie

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Documentpagina's

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Documentpagina's

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| waarde | int |  |

### save() {#save--}
```
public final void save()
```


Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | De opslaanopties. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | document | java.io.OutputStream | De uitvoerstroom. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | filePath | java.lang.String | Het uitvoerbestandspad. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Slaat outputStream op na het toevoegen, bijwerken of verwijderen van annotaties.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| outputStream | java.io.OutputStream | De uitvoerstroom. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | De opslaanopties. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| filePath | java.lang.String | Het uitvoerbestandspad. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | De opslaanopties. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Dispose

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Voegt annotatie toe aan document

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | De annotatie om toe te voegen. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Voegt een collectie annotaties toe aan een document.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | De annotatielijst om toe te voegen. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Werkt documentannotatie bij.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | De annotatie om bij te werken (Id moet worden opgegeven). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Werkt collectie documentannotaties bij.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | De annotatielijst die zal worden ingesteld. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Verwijdert annotatie uit document op basis van Id.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotationId | int | De id van de annotatie die moet worden verwijderd. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Verwijdert annotatie uit document.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Annotatie die moet worden verwijderd. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Verwijdert collectie annotaties uit document op basis van opgegeven annotatie‑ids.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | De id van de annotatie die moet worden verwijderd. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Verwijdert collectie annotaties uit document op basis van opgegeven annotatie‑ids.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | De id van de annotatie die moet worden verwijderd. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Verwijdert collectie annotaties uit document.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | De annotaties die moeten worden verwijderd. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Haalt collecties van documentannotaties op.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - De lijst met annotaties.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Haalt versies op.

**Returns:**
java.util.List<java.lang.Object> - De lijst met versies.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Haalt annotaties op uit versies.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| version | java.lang.Object | De sleutel van de versie die je wilt retourneren |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - De lijst met annotaties van specifieke versies. Als null wordt de laatste geretourneerd.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Haalt collectie documentannotaties op op annotatietype.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | type | int | Het type annotaties dat moet worden geretourneerd. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - De lijst met annotaties per type.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importeer annotaties van document naar XML‑bestand.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | outputPath | java.lang.String | Het uitvoerbestandspad. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Exporteer annotaties uit XML‑document.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
|  | filePath | java.lang.String | Het pad van het invoerbestand. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




