---
title: "Annotator"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar huvudklassen som styr dokumentannoteringsprocessen."
type: docs
weight: 10
url: /sv/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Representerar huvudklassen som styr dokumentannoteringsprocessen.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Initiera annotator-klass som accepterar dokumentväg |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Initiera annotator-klass som accepterar dokumentväg |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Initiera annotator-klass som accepterar dokumentväg |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initiera annotator-klass som accepterar dokumentväg |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Initiera annotator-klass som accepterar dokumentström |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Initiera annotator-klass som accepterar dokumentström |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Initiera annotator-klass som accepterar dokumentström |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initiera annotator-klass som accepterar inputStream-ström |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getDocument()](#getDocument--) | Dokument |
| [getRotation()](#getRotation--) | Document-rotation |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Document-rotation |
| [getProcessPages()](#getProcessPages--) | Document-sidor |
| [setProcessPages(int value)](#setProcessPages-int-) | Document-sidor |
| [save()](#save--) | Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [save(String filePath)](#save-java.lang.String-) | Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Sparar outputStream efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer. |
| [dispose()](#dispose--) | Dispose |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Lägger till annotation i dokumentet |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Lägger till en samling av annotationer i ett dokument. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Uppdaterar dokumentannotation. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Uppdaterar samling av dokumentannotationer. |
| [remove(int annotationId)](#remove-int-) | Tar bort annotation från dokumentet efter Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Tar bort annotation från dokumentet. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Tar bort samling av annotationer från dokumentet med angivna annotation ids. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Tar bort samling av annotationer från dokumentet med angivna annotation ids. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Tar bort samling av annotationer från dokumentet. |
| [get()](#get--) | Hämtar samlingar av dokumentannotationer. |
| [getVersionsList()](#getVersionsList--) | Hämta versioner. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Hämta annotationer från versioner. |
| [get(int type)](#get-int-) | Hämtar samling av dokumentannotationer efter annotationstyp. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importera annotationer från dokument till XML-fil. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Exportera annotationer från XML-dokument. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Initiera annotator-klass som accepterar dokumentväg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | filePath | java.lang.String | Filväg |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Initiera annotator-klass som accepterar dokumentväg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filePath | java.lang.String | Filväg |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laddningsalternativ |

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


Initiera annotator-klass som accepterar dokumentväg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filePath | java.lang.String | Filväg |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-inställningar |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initiera annotator-klass som accepterar dokumentväg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filePath | java.lang.String | Filväg |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laddningsalternativ |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-inställningar |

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


Initiera annotator-klass som accepterar dokumentström

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Dokumentström |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Initiera annotator-klass som accepterar dokumentström

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokumentström |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laddningsalternativ |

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


Initiera annotator-klass som accepterar dokumentström

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokumentström |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-inställningar |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initiera annotator-klass som accepterar inputStream-ström

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokumentström |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Laddningsalternativ |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-inställningar |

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


Dokument

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Document-rotation

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Document-rotation

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Document-sidor

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Document-sidor

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### save() {#save--}
```
public final void save()
```


Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Spara alternativen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | dokument | java.io.OutputStream | Utdataflödet. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | filePath | java.lang.String | Sökvägen till utdatafilen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Sparar outputStream efter att ha lagt till, uppdaterat eller tagit bort annotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Utdataflödet. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Spara alternativen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Sparar dokument efter att ha lagt till, uppdaterat eller tagit bort annotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| filePath | java.lang.String | Sökvägen till utdatafilen. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Spara alternativen. |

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


Lägger till annotation i dokumentet

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anmärkning att lägga till. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Lägger till en samling av annotationer i ett dokument.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | anmärkningar | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Listan med anmärkningar att lägga till. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Uppdaterar dokumentannotation.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anmärkning att uppdatera (Id bör anges). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Uppdaterar samling av dokumentannotationer.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | anmärkningar | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Listan med anmärkningar som ska sättas. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Tar bort annotation från dokumentet efter Id.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotationId | int | Anmärkningens id som måste tas bort. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Tar bort annotation från dokumentet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anmärkning som måste tas bort. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Tar bort samling av annotationer från dokumentet med angivna annotation ids.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anmärkningens id som måste tas bort. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Tar bort samling av annotationer från dokumentet med angivna annotation ids.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | Anmärkningens id som måste tas bort. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Tar bort samling av annotationer från dokumentet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Anmärkningarna som måste tas bort. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Hämtar samlingar av dokumentannotationer.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Listan med anmärkningar.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Hämta versioner.

**Returns:**
java.util.List<java.lang.Object> - Listan med versioner.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Hämta annotationer från versioner.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| version | java.lang.Object | Versionens nyckel för versioner som du vill returnera |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Listan med annotationer från specifika versioner. Om null returneras den sista.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Hämtar samling av dokumentannotationer efter annotationstyp.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | typ | int | Annotationstypen som måste returneras. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Listan med annotationer per typ.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importera annotationer från dokument till XML-fil.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | outputPath | java.lang.String | Sökvägen till utdatafilen. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Exportera annotationer från XML-dokument.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
|  | filePath | java.lang.String | Sökvägen till indatafilen. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




