---
title: "TextRedactionAnnotation"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά ιδιότητες σχολιασμού διαγραφής κειμένου"
type: docs
weight: 26
url: /el/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Αναπαριστά ιδιότητες σχολιασμού διαγραφής κειμένου
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Αρχικοποιεί νέα παρουσία της κλάσης [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getFontColor()](#getFontColor--) | Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου της σημείωσης |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου της σημείωσης |
| [getPoints()](#getPoints--) | Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν τα ορθογώνια με κείμενο |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν τα ορθογώνια με κείμενο |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Συγκρίνει τις Σημειώσεις Κατάργησης Κειμένου χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [equals(Object o)](#equals-java.lang.Object-) | Συγκρίνει τις Σημειώσεις Κατάργησης Κειμένου χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει τον HashCode της Σημείωσης Κατάργησης Κειμένου |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Αρχικοποιεί νέα παρουσία της κλάσης [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου της σημείωσης

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν τα ορθογώνια με κείμενο

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν τα ορθογώνια με κείμενο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Συγκρίνει τις Σημειώσεις Κατάργησης Κειμένου χρησιμοποιώντας τη μέθοδο IEquatable Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | Το αντικείμενο TextRedactionAnnotation για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Συγκρίνει τις Σημειώσεις Κατάργησης Κειμένου χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου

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


Επιστρέφει τον HashCode της Σημείωσης Κατάργησης Κειμένου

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
