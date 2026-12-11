---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά τις ιδιότητες του στοιχείου dropdown"
type: docs
weight: 12
url: /el/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Αναπαριστά τις ιδιότητες του στοιχείου dropdown

--------------------

 **Learn more** 

 *  
 *  
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Αρχικοποιεί νέα παρουσία της κλάσης [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getOptions()](#getOptions--) | Λίστα επιλογών (στοιχεία πτυσσόμενου μενού) που θα εμφανίζονται όταν γίνει κλικ στο στοιχείο |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Λίστα επιλογών (στοιχεία πτυσσόμενου μενού) που θα εμφανίζονται όταν γίνει κλικ στο στοιχείο |
| [getSelectedOption()](#getSelectedOption--) | Αριθμός επιλογής που θα επιλεγεί εξ ορισμού |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Αριθμός επιλογής που θα επιλεγεί εξ ορισμού |
| [getPlaceholder()](#getPlaceholder--) | Κείμενο που εμφανίζεται όταν δεν έχει επιλεγεί καμία επιλογή ακόμη |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Κείμενο που εμφανίζεται όταν δεν έχει επιλεγεί καμία επιλογή ακόμη |
| [getBox()](#getBox--) | Λαμβάνει ή ορίζει τη θέση του στοιχείου |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Λαμβάνει ή ορίζει τη θέση του στοιχείου |
| [getPenColor()](#getPenColor--) | Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου |
| [getPenStyle()](#getPenStyle--) | Λαμβάνει ή ορίζει το στυλ του στυλό του στοιχείου |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Λαμβάνει ή ορίζει το στυλ του στυλό του στοιχείου |
| [getPenWidth()](#getPenWidth--) | Λαμβάνει ή ορίζει το πλάτος του στυλό του στοιχείου |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Λαμβάνει ή ορίζει το πλάτος του στυλό του στοιχείου |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Συγκρίνει το στοιχείο Dropdown χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Συγκρίνει τα στοιχεία Dropdown χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει το HashCode του στοιχείου Dropdown |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Αρχικοποιεί νέα παρουσία της κλάσης [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Λίστα επιλογών (στοιχεία πτυσσόμενου μενού) που θα εμφανίζονται όταν γίνει κλικ στο στοιχείο

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Λίστα επιλογών (στοιχεία πτυσσόμενου μενού) που θα εμφανίζονται όταν γίνει κλικ στο στοιχείο

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Αριθμός επιλογής που θα επιλεγεί εξ ορισμού

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Αριθμός επιλογής που θα επιλεγεί εξ ορισμού

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Κείμενο που εμφανίζεται όταν δεν έχει επιλεγεί καμία επιλογή ακόμη

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Κείμενο που εμφανίζεται όταν δεν έχει επιλεγεί καμία επιλογή ακόμη

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Λαμβάνει ή ορίζει τη θέση του στοιχείου

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Λαμβάνει ή ορίζει τη θέση του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Λαμβάνει ή ορίζει το στυλ του στυλό του στοιχείου

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Λαμβάνει ή ορίζει το στυλ του στυλό του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Λαμβάνει ή ορίζει το πλάτος του στυλό του στοιχείου

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Λαμβάνει ή ορίζει το πλάτος του στυλό του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Συγκρίνει το στοιχείο Dropdown χρησιμοποιώντας τη μέθοδο IEquatable Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | Το αντικείμενο DropdownComponent για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Συγκρίνει τα στοιχεία Dropdown χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| obj | java.lang.Object | Το αντικείμενο για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Επιστρέφει το HashCode του στοιχείου Dropdown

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
