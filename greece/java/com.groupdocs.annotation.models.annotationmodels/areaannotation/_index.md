---
title: "AreaAnnotation"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά ιδιότητες σχολιασμού περιοχής"
type: docs
weight: 11
url: /el/java/com.groupdocs.annotation.models.annotationmodels/areaannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase), com.groupdocs.annotation.models.annotationmodels.AnnotationBaseProps

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IAreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation)
```
public class AreaAnnotation extends AnnotationBaseProps implements IAreaAnnotation
```

Αναπαριστά ιδιότητες σχολιασμού περιοχής
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [AreaAnnotation()](#AreaAnnotation--) | Αρχικοποιεί μια νέα παρουσία της κλάσης [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getPenStyle()](#getPenStyle--) | Λαμβάνει ή ορίζει το στυλ της γραφίδας της σημείωσης |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Λαμβάνει ή ορίζει το στυλ της γραφίδας της σημείωσης |
| [equals(AreaAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-) | Συγκρίνει τις Σημειώσεις Περιοχής χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [equals(Object o)](#equals-java.lang.Object-) |  |
| [hashCode()](#hashCode--) |  |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AreaAnnotation() {#AreaAnnotation--}
```
public AreaAnnotation()
```


Αρχικοποιεί μια νέα παρουσία της κλάσης [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation).

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Λαμβάνει ή ορίζει το στυλ της γραφίδας της σημείωσης

**Returns:**
java.lang.Byte -
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Λαμβάνει ή ορίζει το στυλ της γραφίδας της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### equals(AreaAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.AreaAnnotation-}
```
public final boolean equals(AreaAnnotation other)
```


Συγκρίνει τις Σημειώσεις Περιοχής χρησιμοποιώντας τη μέθοδο IEquatable Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [AreaAnnotation](../../com.groupdocs.annotation.models.annotationmodels/areaannotation) | Το αντικείμενο AreaAnnotation για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Επιστρέφει νέο Instance με τις ίδιες τιμές

**Returns:**
java.lang.Object -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Συγκρίνει τις Base Σχόλια χρησιμοποιώντας τη μέθοδο standard object Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| o | java.lang.Object |  |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Επιστρέφει το HashCode των ιδιοτήτων Message, PageNumber και Type του AnnotationBase

**Returns:**
int
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
