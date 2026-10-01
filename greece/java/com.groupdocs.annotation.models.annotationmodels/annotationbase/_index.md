---
title: "AnnotationBase"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Βασική κλάση για όλους τους τύπους σημειώσεων"
type: docs
weight: 10
url: /el/java/com.groupdocs.annotation.models.annotationmodels/annotationbase/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
com.aspose.ms.System.ICloneable, java.lang.Cloneable, com.aspose.ms.System.IEquatable
```
public abstract class AnnotationBase implements System.ICloneable, Cloneable, System.IEquatable<AnnotationBase>
```

Βασική κλάση για όλους τους τύπους σημειώσεων
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [AnnotationBase()](#AnnotationBase--) |  |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getCounter()](#getCounter--) |  |
| [setCounter(int counter)](#setCounter-int-) |  |
| [getId()](#getId--) | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης |
| [setId(int value)](#setId-int-) | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης |
| [getCreatedOn()](#getCreatedOn--) | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [setCreatedOn(Date value)](#setCreatedOn-java.util.Date-) | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [getMessage()](#getMessage--) | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [setMessage(String value)](#setMessage-java.lang.String-) | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [getPageNumber()](#getPageNumber--) | Λαμβάνει ή ορίζει τον αριθμό σελίδας που θα σχολιαστεί |
| [setPageNumber(Integer value)](#setPageNumber-java.lang.Integer-) | Λαμβάνει ή ορίζει τον αριθμό σελίδας που θα σχολιαστεί |
| [getReplies()](#getReplies--) | Αναπαριστά τη συλλογή απαντήσεων σχολίων |
| [setReplies(List<Reply> value)](#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--) | Αναπαριστά τη συλλογή απαντήσεων σχολίων |
| [getStateBeforeAnnotation()](#getStateBeforeAnnotation--) | Κατάσταση κειμένου πριν την επισήμανση |
| [setStateBeforeAnnotation(Object value)](#setStateBeforeAnnotation-java.lang.Object-) | Κατάσταση κειμένου πριν την επισήμανση |
| [getType()](#getType--) | Λαμβάνει ή ορίζει τον τύπο της επισήμανσης |
| [setType(int value)](#setType-int-) | Λαμβάνει ή ορίζει τον τύπο της επισήμανσης |
| [getUser()](#getUser--) | Λαμβάνει ή ορίζει τον δημιουργό της επισήμανσης |
| [setUser(User value)](#setUser-com.groupdocs.annotation.models.User-) | Λαμβάνει ή ορίζει τον δημιουργό της επισήμανσης |
| [equals(AnnotationBase other)](#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-) | Συγκρίνει τις βασικές επισήμανσεις χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Συγκρίνει τις Base Σχόλια χρησιμοποιώντας τη μέθοδο standard object Equals |
| [hashCode()](#hashCode--) | Επιστρέφει το HashCode των ιδιοτήτων Message, PageNumber και Type του AnnotationBase |
| [deepClone()](#deepClone--) | Επιστρέφει νέο Instance με τις ίδιες τιμές |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### AnnotationBase() {#AnnotationBase--}
```
public AnnotationBase()
```


### getCounter() {#getCounter--}
```
public static int getCounter()
```




**Returns:**
int
### setCounter(int counter) {#setCounter-int-}
```
public static void setCounter(int counter)
```




**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| μετρητής | int |  |

### getId() {#getId--}
```
public final int getId()
```


Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης

**Returns:**
int -
### setId(int value) {#setId-int-}
```
public final void setId(int value)
```


Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### getCreatedOn() {#getCreatedOn--}
```
public final Date getCreatedOn()
```


Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης

**Returns:**
java.util.Date -
### setCreatedOn(Date value) {#setCreatedOn-java.util.Date-}
```
public final void setCreatedOn(Date value)
```


Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.Date |  |

### getMessage() {#getMessage--}
```
public final String getMessage()
```


Λαμβάνει ή ορίζει το μήνυμα της σημείωσης

**Returns:**
java.lang.String -
### setMessage(String value) {#setMessage-java.lang.String-}
```
public final void setMessage(String value)
```


Λαμβάνει ή ορίζει το μήνυμα της σημείωσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.String |  |

### getPageNumber() {#getPageNumber--}
```
public final Integer getPageNumber()
```


Λαμβάνει ή ορίζει τον αριθμό σελίδας που θα σχολιαστεί

**Returns:**
java.lang.Integer -
### setPageNumber(Integer value) {#setPageNumber-java.lang.Integer-}
```
public final void setPageNumber(Integer value)
```


Λαμβάνει ή ορίζει τον αριθμό σελίδας που θα σχολιαστεί

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Integer |  |

### getReplies() {#getReplies--}
```
public final List<Reply> getReplies()
```


Αναπαριστά τη συλλογή απαντήσεων σχολίων

**Returns:**
java.util.List<com.groupdocs.annotation.models.Reply> -
### setReplies(List<Reply> value) {#setReplies-java.util.List-com.groupdocs.annotation.models.Reply--}
```
public final void setReplies(List<Reply> value)
```


Αναπαριστά τη συλλογή απαντήσεων σχολίων

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.util.List<com.groupdocs.annotation.models.Reply> |  |

### getStateBeforeAnnotation() {#getStateBeforeAnnotation--}
```
public final Object getStateBeforeAnnotation()
```


Κατάσταση κειμένου πριν την επισήμανση

**Returns:**
java.lang.Object -
### setStateBeforeAnnotation(Object value) {#setStateBeforeAnnotation-java.lang.Object-}
```
public final void setStateBeforeAnnotation(Object value)
```


Κατάσταση κειμένου πριν την επισήμανση

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | java.lang.Object |  |

### getType() {#getType--}
```
public final int getType()
```


Λαμβάνει ή ορίζει τον τύπο της επισήμανσης

**Returns:**
int -
### setType(int value) {#setType-int-}
```
public final void setType(int value)
```


Λαμβάνει ή ορίζει τον τύπο της επισήμανσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| τιμή | int |  |

### getUser() {#getUser--}
```
public final User getUser()
```


Λαμβάνει ή ορίζει τον δημιουργό της επισήμανσης

**Returns:**
[User](../../com.groupdocs.annotation.models/user) - 
### setUser(User value) {#setUser-com.groupdocs.annotation.models.User-}
```
public final void setUser(User value)
```


Λαμβάνει ή ορίζει τον δημιουργό της επισήμανσης

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| value | [User](../../com.groupdocs.annotation.models/user) |  |

### equals(AnnotationBase other) {#equals-com.groupdocs.annotation.models.annotationmodels.AnnotationBase-}
```
public final boolean equals(AnnotationBase other)
```


Συγκρίνει τις βασικές επισήμανσεις χρησιμοποιώντας τη μέθοδο Equals του IEquatable

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| other | [AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase) | Το αντικείμενο AnnotationBase για σύγκριση με το τρέχον αντικείμενο |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Συγκρίνει τις Base Σχόλια χρησιμοποιώντας τη μέθοδο standard object Equals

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


Επιστρέφει το HashCode των ιδιοτήτων Message, PageNumber και Type του AnnotationBase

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
