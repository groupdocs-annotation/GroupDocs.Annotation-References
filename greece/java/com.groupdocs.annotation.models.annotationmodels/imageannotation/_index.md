---
title: "ImageAnnotation"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά ιδιότητες σχολιασμού εικόνας"
type: docs
weight: 16
url: /el/java/com.groupdocs.annotation.models.annotationmodels/imageannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iimageannotation)
```
public class ImageAnnotation extends AnnotationBase implements IImageAnnotation
```

Αναπαριστά ιδιότητες σχολιασμού εικόνας

--------------------

 **Learn more** 

 *  
 *  
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [ImageAnnotation()](#ImageAnnotation--) | Αρχικοποιεί νέα παρουσία της κλάσης [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getBox()](#getBox--) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [getImagePath()](#getImagePath--) | Λαμβάνει ή ορίζει τη διαδρομή της εικόνας |
| [setImagePath(String value)](#setImagePath-java.lang.String-) | Λαμβάνει ή ορίζει τη διαδρομή της εικόνας |
| [getImageData()](#getImageData--) | Λαμβάνει ή ορίζει τα δεδομένα της εικόνας |
| [setImageData(String value)](#setImageData-java.lang.String-) | Λαμβάνει ή ορίζει τα δεδομένα της εικόνας |
| [getImageExtension()](#getImageExtension--) | Λαμβάνει ή ορίζει τα δεδομένα της εικόνας |
| [setImageExtension(String value)](#setImageExtension-java.lang.String-) |  |
| [getOpacity()](#getOpacity--) | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης |
| [getAngle()](#getAngle--) | Λαμβάνει ή ορίζει τη γωνία περιστροφής της σημείωσης |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Λαμβάνει ή ορίζει τη γωνία περιστροφής της σημείωσης |
| [getZIndex()](#getZIndex--) | Λαμβάνει ή ορίζει το z-index. |
| [setZIndex(Integer value)](#setZIndex-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα της γραφίδας της σημείωσης |
| [getImage()](#getImage--) | Λαμβάνει το αντικείμενο εικόνας |
| [equals(ImageAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-) | Συγκρίνει τις Σημειώσεις Εικόνας χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Συγκρίνει τις Σημειώσεις Εικόνας χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει τον HashCode της Σημείωσης Εικόνας |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ImageAnnotation() {#ImageAnnotation--}
```
public ImageAnnotation()
```


Αρχικοποιεί νέα παρουσία της κλάσης [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation).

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

### getImagePath() {#getImagePath--}
```
public final String getImagePath()
```


Λαμβάνει ή ορίζει τη διαδρομή της εικόνας

**Returns:**
java.lang.String -
### setImagePath(String value) {#setImagePath-java.lang.String-}
```
public final void setImagePath(String value)
```


Λαμβάνει ή ορίζει τη διαδρομή της εικόνας

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getImageData() {#getImageData--}
```
public final String getImageData()
```


Λαμβάνει ή ορίζει τα δεδομένα της εικόνας

**Returns:**
java.lang.String -
### setImageData(String value) {#setImageData-java.lang.String-}
```
public final void setImageData(String value)
```


Λαμβάνει ή ορίζει τα δεδομένα της εικόνας

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getImageExtension() {#getImageExtension--}
```
public final String getImageExtension()
```


Λαμβάνει ή ορίζει τα δεδομένα της εικόνας

**Returns:**
java.lang.String -
### setImageExtension(String value) {#setImageExtension-java.lang.String-}
```
public final void setImageExtension(String value)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Λαμβάνει ή ορίζει τη γωνία περιστροφής της σημείωσης

**Returns:**
java.lang.Double
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Λαμβάνει ή ορίζει τη γωνία περιστροφής της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Double |  |

### getZIndex() {#getZIndex--}
```
public final Integer getZIndex()
```


Λαμβάνει ή ορίζει το z-index. Η προεπιλεγμένη τιμή είναι 0

Η ιδιότητα **z-index** καθορίζει τη σειρά στοίβαξης ενός στοιχείου.

**Returns:**
java.lang.Integer -
### setZIndex(Integer value) {#setZIndex-java.lang.Integer-}
```
public final void setZIndex(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα της γραφίδας της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getImage() {#getImage--}
```
public final System.Drawing.Image getImage()
```


Λαμβάνει το αντικείμενο εικόνας

**Returns:**
com.aspose.ms.System.Drawing.Image -
### equals(ImageAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.ImageAnnotation-}
```
public final boolean equals(ImageAnnotation other)
```


Συγκρίνει τις Σημειώσεις Εικόνας χρησιμοποιώντας τη μέθοδο IEquatable Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [ImageAnnotation](../../com.groupdocs.annotation.models.annotationmodels/imageannotation) | Το αντικείμενο ImageAnnotation για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Συγκρίνει τις Σημειώσεις Εικόνας χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου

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


Επιστρέφει τον HashCode της Σημείωσης Εικόνας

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
