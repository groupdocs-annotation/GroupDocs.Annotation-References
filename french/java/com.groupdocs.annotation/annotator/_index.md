---
title: "Annotateur"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente la classe principale qui contrôle le processus d'annotation du document."
type: docs
weight: 10
url: /fr/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Représente la classe principale qui contrôle le processus d'annotation du document.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Initialise la classe d'annotateur qui accepte le chemin du document |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Initialise la classe d'annotateur qui accepte le chemin du document |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Initialise la classe d'annotateur qui accepte le chemin du document |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialise la classe d'annotateur qui accepte le chemin du document |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Initialise la classe d'annotateur qui accepte le flux du document |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Initialise la classe d'annotateur qui accepte le flux du document |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Initialise la classe d'annotateur qui accepte le flux du document |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialise la classe d'annotateur qui accepte le flux inputStream |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getDocument()](#getDocument--) | Document |
| [getRotation()](#getRotation--) | Rotation du Document |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotation du Document |
| [getProcessPages()](#getProcessPages--) | Pages du Document |
| [setProcessPages(int value)](#setProcessPages-int-) | Pages du Document |
| [save()](#save--) | Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations. |
| [save(String filePath)](#save-java.lang.String-) | Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Enregistre outputStream après l'ajout, la mise à jour ou la suppression des annotations. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations. |
| [dispose()](#dispose--) | Libérer |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Ajoute une annotation au document |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Ajoute une collection d'annotations à un document. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Met à jour l'annotation du document. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Met à jour la collection d'annotations du document. |
| [remove(int annotationId)](#remove-int-) | Supprime l'annotation du document par Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Supprime l'annotation du document. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Supprime la collection d'annotations du document par les identifiants d'annotation fournis. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Supprime la collection d'annotations du document par les identifiants d'annotation fournis. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Supprime la collection d'annotations du document. |
| [get()](#get--) | Obtient les collections d'annotations du document. |
| [getVersionsList()](#getVersionsList--) | Obtenir les versions. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Obtenir les annotations des versions. |
| [get(int type)](#get-int-) | Obtient la collection d'annotations du document par type d'annotation. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importe les annotations du document vers un fichier XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Exporte les annotations d'un document XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Initialise la classe d'annotateur qui accepte le chemin du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | filePath | java.lang.String | Chemin du fichier |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Initialise la classe d'annotateur qui accepte le chemin du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | Chemin du fichier |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Options de chargement |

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


Initialise la classe d'annotateur qui accepte le chemin du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | Chemin du fichier |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Paramètres de l'annotateur |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialise la classe d'annotateur qui accepte le chemin du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | Chemin du fichier |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Options de chargement |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Paramètres de l'annotateur |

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


Initialise la classe d'annotateur qui accepte le flux du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Flux du document |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Initialise la classe d'annotateur qui accepte le flux du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flux du document |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Options de chargement |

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


Initialise la classe d'annotateur qui accepte le flux du document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flux du document |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Paramètres de l'annotateur |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialise la classe d'annotateur qui accepte le flux inputStream

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flux du document |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Options de chargement |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Paramètres de l'annotateur |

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


Rotation du Document

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotation du Document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Pages du Document

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Pages du Document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### save() {#save--}
```
public final void save()
```


Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Les options d'enregistrement. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | document | java.io.OutputStream | Le flux de sortie. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | filePath | java.lang.String | Le chemin du fichier de sortie. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Enregistre outputStream après l'ajout, la mise à jour ou la suppression des annotations.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Le flux de sortie. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Les options d'enregistrement. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Enregistre le document après l'ajout, la mise à jour ou la suppression des annotations.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| filePath | java.lang.String | Le chemin du fichier de sortie. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Les options d'enregistrement. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Libérer

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Ajoute une annotation au document

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'annotation à ajouter. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Ajoute une collection d'annotations à un document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | La liste d'annotations à ajouter. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Met à jour l'annotation du document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'annotation à mettre à jour (l'Id doit être fourni). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Met à jour la collection d'annotations du document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | La liste d'annotations qui sera définie. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Supprime l'annotation du document par Id.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotationId | int | L'ID de l'annotation qui doit être supprimé. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Supprime l'annotation du document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Annotation qui doit être supprimée. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Supprime la collection d'annotations du document par les identifiants d'annotation fournis.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'ID de l'annotation qui doit être supprimé. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Supprime la collection d'annotations du document par les identifiants d'annotation fournis.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | L'ID de l'annotation qui doit être supprimé. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Supprime la collection d'annotations du document.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Les annotations qui doivent être supprimées. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Obtient les collections d'annotations du document.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La liste des annotations.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Obtenir les versions.

**Returns:**
java.util.List<java.lang.Object> - La liste des versions.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Obtenir les annotations des versions.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| version | java.lang.Object | La clé de version des versions que vous souhaitez retourner |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La liste des annotations provenant de versions spécifiques. Si null, renverra la dernière.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Obtient la collection d'annotations du document par type d'annotation.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | type | int | Le type d'annotations qui doit être retourné. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - La liste des annotations par type.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importe les annotations du document vers un fichier XML.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | outputPath | java.lang.String | Le chemin du fichier de sortie. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Exporte les annotations d'un document XML.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
|  | filePath | java.lang.String | Le chemin du fichier d'entrée. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




