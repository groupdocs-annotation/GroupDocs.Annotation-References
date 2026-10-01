---
title: "Annotator"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta la classe principale che controlla il processo di annotazione del documento."
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Rappresenta la classe principale che controlla il processo di annotazione del documento.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Inizializza la classe annotatore che accetta il percorso del documento |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Inizializza la classe annotatore che accetta il percorso del documento |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Inizializza la classe annotatore che accetta il percorso del documento |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inizializza la classe annotatore che accetta il percorso del documento |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Inizializza la classe annotatore che accetta lo stream del documento |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Inizializza la classe annotatore che accetta lo stream del documento |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Inizializza la classe annotatore che accetta lo stream del documento |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Inizializza la classe annotatore che accetta lo stream inputStream |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getDocument()](#getDocument--) | Documento |
| [getRotation()](#getRotation--) | Rotazione del documento |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Rotazione del documento |
| [getProcessPages()](#getProcessPages--) | Pagine del documento |
| [setProcessPages(int value)](#setProcessPages-int-) | Pagine del documento |
| [save()](#save--) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [save(String filePath)](#save-java.lang.String-) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Salva l'outputStream dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni. |
| [dispose()](#dispose--) | Rilascia |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Aggiunge annotazione al documento |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Aggiunge una collezione di annotazioni a un documento. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Aggiorna l'annotazione del documento. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Aggiorna la collezione di annotazioni del documento. |
| [remove(int annotationId)](#remove-int-) | Rimuove l'annotazione dal documento per Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Rimuove l'annotazione dal documento. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Rimuove la collezione di annotazioni dal documento per gli Id di annotazione forniti. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Rimuove la collezione di annotazioni dal documento per gli Id di annotazione forniti. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Rimuove la collezione di annotazioni dal documento. |
| [get()](#get--) | Ottiene le collezioni di annotazioni del documento. |
| [getVersionsList()](#getVersionsList--) | Ottieni le versioni. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Ottieni le annotazioni dalle versioni. |
| [get(int type)](#get-int-) | Ottiene la collezione di annotazioni del documento per tipo di annotazione. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importa le annotazioni dal documento al file XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Esporta le annotazioni dal documento XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Inizializza la classe annotatore che accetta il percorso del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | filePath | java.lang.String | Percorso del file |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Inizializza la classe annotatore che accetta il percorso del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filePath | java.lang.String | Percorso del file |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opzioni di caricamento |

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


Inizializza la classe annotatore che accetta il percorso del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filePath | java.lang.String | Percorso del file |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Impostazioni dell'annotatore |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inizializza la classe annotatore che accetta il percorso del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filePath | java.lang.String | Percorso del file |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opzioni di caricamento |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Impostazioni dell'annotatore |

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


Inizializza la classe annotatore che accetta lo stream del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Flusso del documento |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Inizializza la classe annotatore che accetta lo stream del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flusso del documento |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opzioni di caricamento |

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


Inizializza la classe annotatore che accetta lo stream del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flusso del documento |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Impostazioni dell'annotatore |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Inizializza la classe annotatore che accetta lo stream inputStream

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| inputStream | java.io.InputStream | Flusso del documento |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Opzioni di caricamento |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Impostazioni dell'annotatore |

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


Rotazione del documento

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Rotazione del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Pagine del documento

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Pagine del documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### save() {#save--}
```
public final void save()
```


Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Le opzioni di salvataggio. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | document | java.io.OutputStream | Il flusso di output. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | filePath | java.lang.String | Il percorso del file di output. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Salva l'outputStream dopo aver aggiunto, aggiornato o rimosso le annotazioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Il flusso di output. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Le opzioni di salvataggio. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Salva il documento dopo aver aggiunto, aggiornato o rimosso le annotazioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| filePath | java.lang.String | Il percorso del file di output. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Le opzioni di salvataggio. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Rilascia

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Aggiunge annotazione al documento

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'annotazione da aggiungere. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Aggiunge una collezione di annotazioni a un documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | L'elenco delle annotazioni da aggiungere. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Aggiorna l'annotazione del documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'annotazione da aggiornare (deve essere fornito l'Id). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Aggiorna la collezione di annotazioni del documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | L'elenco delle annotazioni che verrà impostato. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Rimuove l'annotazione dal documento per Id.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotationId | int | L'Id dell'annotazione che deve essere rimosso. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Rimuove l'annotazione dal documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Annotazione che deve essere rimossa. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Rimuove la collezione di annotazioni dal documento per gli Id di annotazione forniti.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | L'Id dell'annotazione che deve essere rimosso. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Rimuove la collezione di annotazioni dal documento per gli Id di annotazione forniti.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | L'Id dell'annotazione che deve essere rimosso. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Rimuove la collezione di annotazioni dal documento.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Le annotazioni che devono essere rimosse. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Ottiene le collezioni di annotazioni del documento.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - L'elenco delle annotazioni.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Ottieni le versioni.

**Returns:**
java.util.List<java.lang.Object> - L'elenco delle versioni.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Ottieni le annotazioni dalle versioni.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| version | java.lang.Object | La chiave della versione delle versioni che desideri restituire |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - L'elenco delle annotazioni da versioni specifiche. Se null restituisce l'ultima.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Ottiene la collezione di annotazioni del documento per tipo di annotazione.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | tipo | int | Il tipo di annotazione che deve essere restituito. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - L'elenco delle annotazioni per tipo.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importa le annotazioni dal documento al file XML.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | outputPath | java.lang.String | Il percorso del file di output. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Esporta le annotazioni dal documento XML.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
|  | filePath | java.lang.String | Il percorso del file di input. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




