---
title: "PointAnnotation"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά ιδιότητες σχολιασμού σημείου"
type: docs
weight: 18
url: /el/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Αναπαριστά ιδιότητες σχολιασμού σημείου
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Αρχικοποιεί μια νέα παρουσία της κλάσης [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getBox()](#getBox--) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Συγκρίνει τις επισήμανσεις σημείου χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Συγκρίνει τις επισήμανσεις σημείου χρησιμοποιώντας την τυπική μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει τον κωδικό HashCode της επισήμανσης σημείου |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Αρχικοποιεί μια νέα παρουσία της κλάσης [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Λαμβάνει ή ορίζει τη θέση της σημείωσης

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Λαμβάνει ή ορίζει τη θέση της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Συγκρίνει τις επισήμανσεις σημείου χρησιμοποιώντας τη μέθοδο Equals του IEquatable

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | Το αντικείμενο PointAnnotation για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Συγκρίνει τις επισήμανσεις σημείου χρησιμοποιώντας την τυπική μέθοδο Equals του αντικειμένου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| o | java.lang.Object | Το αντικείμενο για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Επιστρέφει τον κωδικό HashCode της επισήμανσης σημείου

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Επιστρέφει νέο Instance με τις ίδιες τιμές

**Returns:**
java.lang.Object -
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
