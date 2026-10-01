---
title: "WatermarkAnnotation"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά ιδιότητες σχολιασμού υδατογραφήματος"
type: docs
weight: 28
url: /el/java/com.groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IWatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation)
```
public class WatermarkAnnotation extends AnnotationBase implements IWatermarkAnnotation
```

Αναπαριστά ιδιότητες σχολιασμού υδατογραφήματος
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [WatermarkAnnotation()](#WatermarkAnnotation--) | Αρχικοποιεί μια νέα παρουσία της κλάσης [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getBox()](#getBox--) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Λαμβάνει ή ορίζει τη θέση της σημείωσης |
| [getAutoScale()](#getAutoScale--) | Λαμβάνει ή ορίζει αυτόματη κλίμακα για το υδατογράφημα |
| [setAutoScale(Boolean value)](#setAutoScale-java.lang.Boolean-) | Λαμβάνει ή ορίζει αυτόματη κλίμακα για το υδατογράφημα |
| [getText()](#getText--) | Λαμβάνει ή ορίζει το κείμενο του υδατογραφήματος |
| [setText(String value)](#setText-java.lang.String-) | Λαμβάνει ή ορίζει το κείμενο του υδατογραφήματος |
| [getFontColor()](#getFontColor--) | Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου του υδατογραφήματος |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου του υδατογραφήματος |
| [getFontFamily()](#getFontFamily--) | Λαμβάνει ή ορίζει την οικογένεια γραμματοσειράς του κειμένου του υδατογραφήματος |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Λαμβάνει ή ορίζει την οικογένεια γραμματοσειράς του κειμένου του υδατογραφήματος |
| [getFontSize()](#getFontSize--) | Λαμβάνει ή ορίζει το μέγεθος γραμματοσειράς του κειμένου του υδατογραφήματος |
| [setFontSize(Double value)](#setFontSize-java.lang.Double-) | Λαμβάνει ή ορίζει το μέγεθος γραμματοσειράς του κειμένου του υδατογραφήματος |
| [getOpacity()](#getOpacity--) | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης |
| [getAngle()](#getAngle--) | Λαμβάνει ή ορίζει τη γωνία περιστροφής του υδατογραφήματος |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Λαμβάνει ή ορίζει τη γωνία περιστροφής του υδατογραφήματος |
| [equals(WatermarkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-) | Συγκρίνει τις σημειώσεις υδατογραφήματος χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Συγκρίνει τις σημειώσεις υδατογραφήματος χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει τον κωδικό κατακερματισμού (HashCode) της σημείωσης υδατογραφήματος |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [getHorizontalAlignment()](#getHorizontalAlignment--) | Λαμβάνει ή ορίζει την οριζόντια στοίχιση του υδατογραφήματος στο έγγραφο |
| [setHorizontalAlignment(Integer value)](#setHorizontalAlignment-java.lang.Integer-) | Λαμβάνει ή ορίζει την οριζόντια στοίχιση του υδατογραφήματος στο έγγραφο |
| [getVerticalAlignment()](#getVerticalAlignment--) | Λαμβάνει ή ορίζει την κάθετη στοίχιση του υδατογραφήματος στο έγγραφο |
| [setVerticalAlignment(Integer value)](#setVerticalAlignment-java.lang.Integer-) | Λαμβάνει ή ορίζει την κάθετη στοίχιση του υδατογραφήματος στο έγγραφο |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### WatermarkAnnotation() {#WatermarkAnnotation--}
```
public WatermarkAnnotation()
```


Αρχικοποιεί μια νέα παρουσία της κλάσης [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation).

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

### getAutoScale() {#getAutoScale--}
```
public final Boolean getAutoScale()
```


Λαμβάνει ή ορίζει αυτόματη κλίμακα για το υδατογράφημα

**Returns:**
java.lang.Boolean -
### setAutoScale(Boolean value) {#setAutoScale-java.lang.Boolean-}
```
public final void setAutoScale(Boolean value)
```


Λαμβάνει ή ορίζει αυτόματη κλίμακα για το υδατογράφημα

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Boolean |  |

### getText() {#getText--}
```
public final String getText()
```


Λαμβάνει ή ορίζει το κείμενο του υδατογραφήματος

**Returns:**
java.lang.String -
### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


Λαμβάνει ή ορίζει το κείμενο του υδατογραφήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου του υδατογραφήματος

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου του υδατογραφήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getFontFamily() {#getFontFamily--}
```
public final String getFontFamily()
```


Λαμβάνει ή ορίζει την οικογένεια γραμματοσειράς του κειμένου του υδατογραφήματος

**Returns:**
java.lang.String -
### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public final void setFontFamily(String value)
```


Λαμβάνει ή ορίζει την οικογένεια γραμματοσειράς του κειμένου του υδατογραφήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getFontSize() {#getFontSize--}
```
public final Double getFontSize()
```


Λαμβάνει ή ορίζει το μέγεθος γραμματοσειράς του κειμένου του υδατογραφήματος

**Returns:**
java.lang.Double -
### setFontSize(Double value) {#setFontSize-java.lang.Double-}
```
public final void setFontSize(Double value)
```


Λαμβάνει ή ορίζει το μέγεθος γραμματοσειράς του κειμένου του υδατογραφήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Double |  |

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


Λαμβάνει ή ορίζει τη γωνία περιστροφής του υδατογραφήματος

**Returns:**
java.lang.Double -
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Λαμβάνει ή ορίζει τη γωνία περιστροφής του υδατογραφήματος

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Double |  |

### equals(WatermarkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-}
```
public final boolean equals(WatermarkAnnotation other)
```


Συγκρίνει τις σημειώσεις υδατογραφήματος χρησιμοποιώντας τη μέθοδο Equals του IEquatable

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) | Το αντικείμενο WatermarkAnnotation για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Συγκρίνει τις σημειώσεις υδατογραφήματος χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου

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


Επιστρέφει τον κωδικό κατακερματισμού (HashCode) της σημείωσης υδατογραφήματος

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Επιστρέφει νέο Instance με τις ίδιες τιμές

**Returns:**
java.lang.Object -
### getHorizontalAlignment() {#getHorizontalAlignment--}
```
public final Integer getHorizontalAlignment()
```


Λαμβάνει ή ορίζει την οριζόντια στοίχιση του υδατογραφήματος στο έγγραφο

**Returns:**
java.lang.Integer -
### setHorizontalAlignment(Integer value) {#setHorizontalAlignment-java.lang.Integer-}
```
public final void setHorizontalAlignment(Integer value)
```


Λαμβάνει ή ορίζει την οριζόντια στοίχιση του υδατογραφήματος στο έγγραφο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getVerticalAlignment() {#getVerticalAlignment--}
```
public final Integer getVerticalAlignment()
```


Λαμβάνει ή ορίζει την κάθετη στοίχιση του υδατογραφήματος στο έγγραφο

**Returns:**
java.lang.Integer -
### setVerticalAlignment(Integer value) {#setVerticalAlignment-java.lang.Integer-}
```
public final void setVerticalAlignment(Integer value)
```


Λαμβάνει ή ορίζει την κάθετη στοίχιση του υδατογραφήματος στο έγγραφο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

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
