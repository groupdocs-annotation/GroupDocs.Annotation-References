---
title: "Annotator"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt die Hauptklasse dar, die den Dokumentannotierungsprozess steuert."
type: docs
weight: 10
url: /de/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Stellt die Hauptklasse dar, die den Dokumentannotierungsprozess steuert.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Initialisiere die Annotator-Klasse, die den inputStream-Stream akzeptiert |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getDocument()](#getDocument--) | Dokument |
| [getRotation()](#getRotation--) | Dokumentrotation |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Dokumentrotation |
| [getProcessPages()](#getProcessPages--) | Dokumentseiten |
| [setProcessPages(int value)](#setProcessPages-int-) | Dokumentseiten |
| [save()](#save--) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [save(String filePath)](#save-java.lang.String-) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Speichert den outputStream nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [dispose()](#dispose--) | Freigeben |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Fügt dem Dokument eine Anmerkung hinzu |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Fügt einem Dokument eine Sammlung von Anmerkungen hinzu. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Aktualisiert die Anmerkung des Dokuments. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Aktualisiert die Sammlung von Anmerkungen des Dokuments. |
| [remove(int annotationId)](#remove-int-) | Entfernt die Anmerkung aus dem Dokument anhand der ID. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Entfernt die Anmerkung aus dem Dokument. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Entfernt eine Sammlung von Anmerkungen aus dem Dokument anhand der bereitgestellten Anmerkungs-IDs. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Entfernt eine Sammlung von Anmerkungen aus dem Dokument anhand der bereitgestellten Anmerkungs-IDs. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Entfernt eine Sammlung von Anmerkungen aus dem Dokument. |
| [get()](#get--) | Ermittelt Sammlungen von Dokument-Anmerkungen. |
| [getVersionsList()](#getVersionsList--) | Versionen abrufen. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Anmerkungen aus Versionen abrufen. |
| [get(int type)](#get-int-) | Ermittelt eine Sammlung von Dokument-Anmerkungen nach Anmerkungstyp. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Importiere Anmerkungen aus dem Dokument in eine XML-Datei. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Exportiere Anmerkungen aus einem XML-Dokument. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | filePath | java.lang.String | Dateipfad |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| filePath | java.lang.String | Dateipfad |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Ladeoptionen |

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


Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| filePath | java.lang.String | Dateipfad |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-Einstellungen |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialisiere die Annotator-Klasse, die den Dokumentpfad akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| filePath | java.lang.String | Dateipfad |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Ladeoptionen |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-Einstellungen |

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


Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Dokument-Stream |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokument-Stream |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Ladeoptionen |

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


Initialisiere die Annotator-Klasse, die den Dokument-Stream akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokument-Stream |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-Einstellungen |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Initialisiere die Annotator-Klasse, die den inputStream-Stream akzeptiert

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| inputStream | java.io.InputStream | Dokument-Stream |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Ladeoptionen |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Annotator-Einstellungen |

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


Dokumentrotation

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Dokumentrotation

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Dokumentseiten

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Dokumentseiten

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### save() {#save--}
```
public final void save()
```


Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Die Speicheroptionen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | Dokument | java.io.OutputStream | Der Ausgabestream. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | filePath | java.lang.String | Der Pfad der Ausgabedatei. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Speichert den outputStream nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Der Ausgabestream. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Die Speicheroptionen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| filePath | java.lang.String | Der Pfad der Ausgabedatei. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Die Speicheroptionen. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Freigeben

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Fügt dem Dokument eine Anmerkung hinzu

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Die hinzuzufügende Anmerkung. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Fügt einem Dokument eine Sammlung von Anmerkungen hinzu.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | Anmerkungen | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Die hinzuzufügende Anmerkungsliste. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Aktualisiert die Anmerkung des Dokuments.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Die zu aktualisierende Anmerkung (Id muss angegeben werden). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Aktualisiert die Sammlung von Anmerkungen des Dokuments.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | Anmerkungen | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Die Anmerkungsliste, die gesetzt wird. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Entfernt die Anmerkung aus dem Dokument anhand der ID.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotationId | int | Die ID der Anmerkung, die entfernt werden muss. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Entfernt die Anmerkung aus dem Dokument.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Anmerkung, die entfernt werden muss. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Entfernt eine Sammlung von Anmerkungen aus dem Dokument anhand der bereitgestellten Anmerkungs-IDs.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Die ID der Anmerkung, die entfernt werden muss. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Entfernt eine Sammlung von Anmerkungen aus dem Dokument anhand der bereitgestellten Anmerkungs-IDs.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | Die ID der Anmerkung, die entfernt werden muss. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Entfernt eine Sammlung von Anmerkungen aus dem Dokument.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Die Anmerkungen, die entfernt werden müssen. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Ermittelt Sammlungen von Dokument-Anmerkungen.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Die Liste der Anmerkungen.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Versionen abrufen.

**Returns:**
java.util.List<java.lang.Object> - Die Liste der Versionen.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Anmerkungen aus Versionen abrufen.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Version | java.lang.Object | Der Schlüssel der Versionen, die Sie zurückgeben möchten |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Die Liste der Anmerkungen aus bestimmten Versionen. Wenn null, wird die letzte zurückgegeben.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Ermittelt eine Sammlung von Dokument-Anmerkungen nach Anmerkungstyp.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | Typ | int | Der Anmerkungstyp, der zurückgegeben werden muss. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Die Liste der Anmerkungen nach Typ.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Importiere Anmerkungen aus dem Dokument in eine XML-Datei.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | outputPath | java.lang.String | Der Pfad der Ausgabedatei. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Exportiere Anmerkungen aus einem XML-Dokument.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
|  | filePath | java.lang.String | Der Pfad zur Eingabedatei. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




