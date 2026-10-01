---
title: "ButtonComponent"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αναπαριστά τις ιδιότητες του Button"
type: docs
weight: 10
url: /el/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

Αναπαριστά τις ιδιότητες του Button

--------------------

 **Learn more** 

 *  
 *  
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | Αρχικοποιεί νέα παρουσία της κλάσης [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getBox()](#getBox--) | Λαμβάνει ή ορίζει τη θέση του στοιχείου |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Λαμβάνει ή ορίζει τη θέση του στοιχείου |
| [getStyle()](#getStyle--) | Λαμβάνει ή ορίζει το περίγραμμα της σημείωσης |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Λαμβάνει ή ορίζει το περίγραμμα της σημείωσης |
| [getBorderWidth()](#getBorderWidth--) | Λαμβάνει ή ορίζει το πλάτος του περιγράμματος της σημείωσης |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | Λαμβάνει ή ορίζει το πλάτος του περιγράμματος της σημείωσης |
| [getBorderColor()](#getBorderColor--) | Λαμβάνει ή ορίζει το χρώμα του περιγράμματος της σημείωσης |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα του περιγράμματος της σημείωσης |
| [getAlternateName()](#getAlternateName--) | Λαμβάνει ή ορίζει το εναλλακτικό όνομα του στοιχείου. Το εναλλακτικό όνομα χρησιμοποιείται ως tooltip πεδίου στο Adobe Acrobat. |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | Λαμβάνει ή ορίζει το εναλλακτικό όνομα του στοιχείου. Το εναλλακτικό όνομα χρησιμοποιείται ως tooltip πεδίου στο Adobe Acrobat. |
| [getPartialName()](#getPartialName--) | Λαμβάνει ή ορίζει το μερικό όνομα του στοιχείου |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | Λαμβάνει ή ορίζει το μερικό όνομα του στοιχείου |
| [getNormalCaption()](#getNormalCaption--) | Λαμβάνει ή ορίζει τη φυσική λεζάντα του στοιχείου |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | Λαμβάνει ή ορίζει τη φυσική λεζάντα του στοιχείου |
| [getRolloverCaption()](#getRolloverCaption--) | Λαμβάνει ή ορίζει τη λεζάντα rollover του κουμπιού που θα εμφανίζεται όταν ο χρήστης μετακινεί τον κέρσορα στην ενεργή περιοχή του χωρίς να πατήσει το κουμπί του ποντικιού. |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | Λαμβάνει ή ορίζει τη λεζάντα rollover του κουμπιού που θα εμφανίζεται όταν ο χρήστης μετακινεί τον κέρσορα στην ενεργή περιοχή του χωρίς να πατήσει το κουμπί του ποντικιού. |
| [getPenColor()](#getPenColor--) | Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου |
| [getButtonColor()](#getButtonColor--) | Λαμβάνει ή ορίζει το χρώμα του στοιχείου |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | Λαμβάνει ή ορίζει το χρώμα του στοιχείου |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | Συγκρίνει τα στοιχεία Button χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [equals(Object obj)](#equals-java.lang.Object-) | Συγκρίνει τα στοιχεία Button χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [hashCode()](#hashCode--) | Επιστρέφει το HashCode του στοιχείου Button |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


Αρχικοποιεί νέα παρουσία της κλάσης [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent).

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

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Λαμβάνει ή ορίζει το περίγραμμα της σημείωσης

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Λαμβάνει ή ορίζει το περίγραμμα της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


Λαμβάνει ή ορίζει το πλάτος του περιγράμματος της σημείωσης

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


Λαμβάνει ή ορίζει το πλάτος του περιγράμματος της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


Λαμβάνει ή ορίζει το χρώμα του περιγράμματος της σημείωσης

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα του περιγράμματος της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


Λαμβάνει ή ορίζει το εναλλακτικό όνομα του στοιχείου. Το εναλλακτικό όνομα χρησιμοποιείται ως tooltip πεδίου στο Adobe Acrobat.

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


Λαμβάνει ή ορίζει το εναλλακτικό όνομα του στοιχείου. Το εναλλακτικό όνομα χρησιμοποιείται ως tooltip πεδίου στο Adobe Acrobat.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


Λαμβάνει ή ορίζει το μερικό όνομα του στοιχείου

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


Λαμβάνει ή ορίζει το μερικό όνομα του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


Λαμβάνει ή ορίζει τη φυσική λεζάντα του στοιχείου

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


Λαμβάνει ή ορίζει τη φυσική λεζάντα του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


Λαμβάνει ή ορίζει τη λεζάντα rollover του κουμπιού που θα εμφανίζεται όταν ο χρήστης μετακινεί τον κέρσορα στην ενεργή περιοχή του χωρίς να πατήσει το κουμπί του ποντικιού.

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


Λαμβάνει ή ορίζει τη λεζάντα rollover του κουμπιού που θα εμφανίζεται όταν ο χρήστης μετακινεί τον κέρσορα στην ενεργή περιοχή του χωρίς να πατήσει το κουμπί του ποντικιού.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα του στυλό του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


Λαμβάνει ή ορίζει το χρώμα του στοιχείου

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


Λαμβάνει ή ορίζει το χρώμα του στοιχείου

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


Συγκρίνει τα στοιχεία Button χρησιμοποιώντας τη μέθοδο IEquatable Equals

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | Το αντικείμενο ButtonComponent για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Συγκρίνει τα στοιχεία Button χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου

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


Επιστρέφει το HashCode του στοιχείου Button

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
