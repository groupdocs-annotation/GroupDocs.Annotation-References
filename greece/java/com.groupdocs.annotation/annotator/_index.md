---
title: "Annotator"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αντιπροσωπεύει την κύρια κlass που ελέγχει τη διαδικασία επισήμανσης εγγράφου."
type: docs
weight: 10
url: /el/java/com.groupdocs.annotation/annotator/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.IDisposable, java.io.Closeable
```
public class Annotator implements System.IDisposable, Closeable
```

Αντιπροσωπεύει την κύρια κlass που ελέγχει τη διαδικασία επισήμανσης εγγράφου.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [Annotator(String filePath)](#Annotator-java.lang.String-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου |
| [Annotator(String filePath, LoadOptions loadOptions)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου |
| [Annotator(String filePath, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.AnnotatorSettings-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου |
| [Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου |
| [Annotator(InputStream inputStream)](#Annotator-java.io.InputStream-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου |
| [Annotator(InputStream inputStream, LoadOptions loadOptions)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου |
| [Annotator(InputStream inputStream, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.AnnotatorSettings-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου |
| [Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)](#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-) | Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή inputStream |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getDocument()](#getDocument--) | Έγγραφο |
| [getRotation()](#getRotation--) | Περιστροφή εγγράφου |
| [setRotation(Byte value)](#setRotation-java.lang.Byte-) | Περιστροφή εγγράφου |
| [getProcessPages()](#getProcessPages--) | Σελίδες εγγράφου |
| [setProcessPages(int value)](#setProcessPages-int-) | Σελίδες εγγράφου |
| [save()](#save--) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [save(SaveOptions saveOptions)](#save-com.groupdocs.annotation.options.export.SaveOptions-) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [save(OutputStream document)](#save-java.io.OutputStream-) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [save(String filePath)](#save-java.lang.String-) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [save(OutputStream outputStream, SaveOptions saveOptions)](#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-) | Αποθηκεύει το outputStream μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [save(String filePath, SaveOptions saveOptions)](#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations. |
| [dispose()](#dispose--) | Απόρριψη |
| [add(AnnotationBase annotation)](#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Προσθέτει annotation στο έγγραφο |
| [add(List<AnnotationBase> annotations)](#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Προσθέτει συλλογή annotations σε ένα έγγραφο. |
| [update(AnnotationBase newAnnotation)](#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Ενημερώνει το annotation του εγγράφου. |
| [update(List<AnnotationBase> annotations)](#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Ενημερώνει τη συλλογή των annotations του εγγράφου. |
| [remove(int annotationId)](#remove-int-) | Αφαιρεί annotation από το έγγραφο με Id. |
| [remove(AnnotationBase annotation)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Αφαιρεί annotation από το έγγραφο. |
| [remove(AnnotationBase[] annotationsToDelete)](#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-) | Αφαιρεί τη συλλογή των annotations από το έγγραφο με τα παρεχόμενα ids των annotations. |
| [remove(List<Integer> annotationsIdsToDelete)](#remove-java.util.List-java.lang.Integer--) | Αφαιρεί τη συλλογή των annotations από το έγγραφο με τα παρεχόμενα ids των annotations. |
| [removeInternal(List<AnnotationBase> annotationsToDelete)](#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--) | Αφαιρεί τη συλλογή των annotations από το έγγραφο. |
| [get()](#get--) | Λαμβάνει συλλογές των annotations του εγγράφου. |
| [getVersionsList()](#getVersionsList--) | Λάβετε εκδόσεις. |
| [getVersion(Object version)](#getVersion-java.lang.Object-) | Λάβετε annotations από εκδόσεις. |
| [get(int type)](#get-int-) | Λαμβάνει τη συλλογή των annotations του εγγράφου ανά τύπο annotation. |
| [importAnnotationsFromDocument(String outputPath)](#importAnnotationsFromDocument-java.lang.String-) | Εισάγει annotations από το έγγραφο σε αρχείο XML. |
| [exportAnnotationsFromDocument(String filePath)](#exportAnnotationsFromDocument-java.lang.String-) | Εξάγει annotations από έγγραφο XML. |
| [close()](#close--) |  |
### Annotator(String filePath) {#Annotator-java.lang.String-}
```
public Annotator(String filePath)
```


Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | filePath | java.lang.String | Διαδρομή αρχείου |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(String filePath, LoadOptions loadOptions)
```


Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filePath | java.lang.String | Διαδρομή αρχείου |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Επιλογές φόρτωσης |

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


Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filePath | java.lang.String | Διαδρομή αρχείου |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Ρυθμίσεις Annotator |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.lang.String-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(String filePath, LoadOptions loadOptions, AnnotatorSettings settings)
```


Αρχικοποιήστε την κλάση annotator που δέχεται τη διαδρομή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filePath | java.lang.String | Διαδρομή αρχείου |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Επιλογές φόρτωσης |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Ρυθμίσεις Annotator |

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


Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | inputStream | java.io.InputStream | Ροή εγγράφου |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions)
```


Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| inputStream | java.io.InputStream | Ροή εγγράφου |
|  | loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Επιλογές φόρτωσης |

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


Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή του εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| inputStream | java.io.InputStream | Ροή εγγράφου |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Ρυθμίσεις Annotator |

--------------------

 **Learn more** 

 *  
 *   |

### Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings) {#Annotator-java.io.InputStream-com.groupdocs.annotation.options.LoadOptions-com.groupdocs.annotation.AnnotatorSettings-}
```
public Annotator(InputStream inputStream, LoadOptions loadOptions, AnnotatorSettings settings)
```


Αρχικοποιήστε την κλάση annotator που δέχεται τη ροή inputStream

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| inputStream | java.io.InputStream | Ροή εγγράφου |
| loadOptions | [LoadOptions](../../com.groupdocs.annotation.options/loadoptions) | Επιλογές φόρτωσης |
|  | settings | [AnnotatorSettings](../../com.groupdocs.annotation/annotatorsettings) | Ρυθμίσεις Annotator |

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


Έγγραφο

**Returns:**
[Document](../../com.groupdocs.annotation/document) - 
### getRotation() {#getRotation--}
```
public final Byte getRotation()
```


Περιστροφή εγγράφου

**Returns:**
java.lang.Byte -
### setRotation(Byte value) {#setRotation-java.lang.Byte-}
```
public final void setRotation(Byte value)
```


Περιστροφή εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### getProcessPages() {#getProcessPages--}
```
public final int getProcessPages()
```


Σελίδες εγγράφου

**Returns:**
int -
### setProcessPages(int value) {#setProcessPages-int-}
```
public final void setProcessPages(int value)
```


Σελίδες εγγράφου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### save() {#save--}
```
public final void save()
```


Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *  

### save(SaveOptions saveOptions) {#save-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(SaveOptions saveOptions)
```


Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Οι επιλογές αποθήκευσης. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream document) {#save-java.io.OutputStream-}
```
public final void save(OutputStream document)
```


Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | document | java.io.OutputStream | Η ροή εξόδου. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath) {#save-java.lang.String-}
```
public final void save(String filePath)
```


Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | filePath | java.lang.String | Η διαδρομή αρχείου εξόδου. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(OutputStream outputStream, SaveOptions saveOptions) {#save-java.io.OutputStream-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(OutputStream outputStream, SaveOptions saveOptions)
```


Αποθηκεύει το outputStream μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| outputStream | java.io.OutputStream | Η ροή εξόδου. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Οι επιλογές αποθήκευσης. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### save(String filePath, SaveOptions saveOptions) {#save-java.lang.String-com.groupdocs.annotation.options.export.SaveOptions-}
```
public final void save(String filePath, SaveOptions saveOptions)
```


Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| filePath | java.lang.String | Η διαδρομή αρχείου εξόδου. |
|  | saveOptions | [SaveOptions](../../com.groupdocs.annotation.options.export/saveoptions) | Οι επιλογές αποθήκευσης. |

--------------------

 **Learn more about saving annotated documents** 

 *  
 *  
 *   |

### dispose() {#dispose--}
```
public final void dispose()
```


Απόρριψη

### add(AnnotationBase annotation) {#add-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void add(AnnotationBase annotation)
```


Προσθέτει annotation στο έγγραφο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Η σημείωση προς προσθήκη. |

--------------------

 **Learn more** 

 *   |

### add(List<AnnotationBase> annotations) {#add-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void add(List<AnnotationBase> annotations)
```


Προσθέτει συλλογή annotations σε ένα έγγραφο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Η λίστα σημειώσεων προς προσθήκη. |

--------------------

 **Learn more** 

 *   |

### update(AnnotationBase newAnnotation) {#update-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void update(AnnotationBase newAnnotation)
```


Ενημερώνει το annotation του εγγράφου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | newAnnotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Η σημείωση προς ενημέρωση (πρέπει να δοθεί το Id). |

--------------------

 **Learn more** 

 *   |

### update(List<AnnotationBase> annotations) {#update-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void update(List<AnnotationBase> annotations)
```


Ενημερώνει τη συλλογή των annotations του εγγράφου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotations | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Η λίστα σημειώσεων που θα οριστεί. |

--------------------

 **Learn more** 

 *   |

### remove(int annotationId) {#remove-int-}
```
public final void remove(int annotationId)
```


Αφαιρεί annotation από το έγγραφο με Id.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotationId | int | Το Id της σημείωσης που πρέπει να αφαιρεθεί. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase annotation) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final void remove(AnnotationBase annotation)
```


Αφαιρεί annotation από το έγγραφο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotation | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Σημείωση που πρέπει να αφαιρεθεί. |

--------------------

 **Learn more** 

 *   |

### remove(AnnotationBase[] annotationsToDelete) {#remove-com.groupdocs.annotation.models.annotationmodels.AnnotationBase...-}
```
public final void remove(AnnotationBase[] annotationsToDelete)
```


Αφαιρεί τη συλλογή των annotations από το έγγραφο με τα παρεχόμενα ids των annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotationsToDelete | [AnnotationBase\[\]](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Το Id της σημείωσης που πρέπει να αφαιρεθεί. |

--------------------

 **Learn more** 

 *   |

### remove(List<Integer> annotationsIdsToDelete) {#remove-java.util.List-java.lang.Integer--}
```
public final void remove(List<Integer> annotationsIdsToDelete)
```


Αφαιρεί τη συλλογή των annotations από το έγγραφο με τα παρεχόμενα ids των annotations.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotationsIdsToDelete | java.util.List<java.lang.Integer> | Το Id της σημείωσης που πρέπει να αφαιρεθεί. |

--------------------

 **Learn more** 

 *   |

### removeInternal(List<AnnotationBase> annotationsToDelete) {#removeInternal-java.util.List-com.groupdocs.annotation.models.annotationmodels.AnnotationBase--}
```
public final void removeInternal(List<AnnotationBase> annotationsToDelete)
```


Αφαιρεί τη συλλογή των annotations από το έγγραφο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | annotationsToDelete | java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> | Οι σημειώσεις που πρέπει να αφαιρεθούν. |

--------------------

 **Learn more** 

 *   |

### get() {#get--}
```
public final List<AnnotationBase> get()
```


Λαμβάνει συλλογές των annotations του εγγράφου.

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Η λίστα των σημειώσεων.

--------------------

 **Learn more** 

 *  
### getVersionsList() {#getVersionsList--}
```
public final List<Object> getVersionsList()
```


Λάβετε εκδόσεις.

**Returns:**
java.util.List<java.lang.Object> - Η λίστα των εκδόσεων.
### getVersion(Object version) {#getVersion-java.lang.Object-}
```
public final List<AnnotationBase> getVersion(Object version)
```


Λάβετε annotations από εκδόσεις.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| version | java.lang.Object | Το κλειδί της έκδοσης των εκδόσεων που θέλετε να επιστρέψετε |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Η λίστα των σημειώσεων από συγκεκριμένες εκδόσεις. Εάν είναι null θα επιστρέψει την τελευταία.
### get(int type) {#get-int-}
```
public final List<AnnotationBase> get(int type)
```


Λαμβάνει τη συλλογή των annotations του εγγράφου ανά τύπο annotation.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | type | int | Ο τύπος των σημειώσεων που πρέπει να επιστραφεί. |

--------------------

 **Learn more** 

 *   |

**Returns:**
java.util.List<com.groupdocs.annotation.models.annotationmodels.AnnotationBase> - Η λίστα των σημειώσεων ανά τύπο.
### importAnnotationsFromDocument(String outputPath) {#importAnnotationsFromDocument-java.lang.String-}
```
public final void importAnnotationsFromDocument(String outputPath)
```


Εισάγει annotations από το έγγραφο σε αρχείο XML.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | outputPath | java.lang.String | Η διαδρομή αρχείου εξόδου. |

--------------------

 **Learn more** 

 *   |

### exportAnnotationsFromDocument(String filePath) {#exportAnnotationsFromDocument-java.lang.String-}
```
public final void exportAnnotationsFromDocument(String filePath)
```


Εξάγει annotations από έγγραφο XML.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
|  | filePath | java.lang.String | Η διαδρομή του αρχείου εισόδου. |

--------------------

 **Learn more** 

 *   |

### close() {#close--}
```
public void close()
```




