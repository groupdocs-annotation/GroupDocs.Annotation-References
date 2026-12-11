---
title: "Κλάση DropdownComponent"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "Η κλάση GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.DropdownComponent. Αντιπροσωπεύει τις ιδιότητες του στοιχείου dropdown"
type: docs
weight: 820
url: /el/net/groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
## DropdownComponent class

Αναπαριστά τις ιδιότητες του στοιχείου πτυσσόμενου μενού

```csharp
public class DropdownComponent : AnnotationBase, IDropdownComponent
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [DropdownComponent](dropdowncomponent/)() | Αρχικοποιεί μια νέα παρουσία της κλάσης `DropdownComponent`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/box/) { get; set; } | Λαμβάνει ή ορίζει τη θέση του στοιχείου |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [Options](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/options/) { get; set; } | Λίστα επιλογών (στοιχεία αναπτυσσόμενου μενού) που θα εμφανιστούν όταν το στοιχείο κλικάρεται |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/pencolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα της πένας του στοιχείου |
| [PenStyle](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/penstyle/) { get; set; } | Λαμβάνει ή ορίζει το στυλ της πένας του στοιχείου |
| [PenWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/penwidth/) { get; set; } | Λαμβάνει ή ορίζει το πλάτος της πένας του στοιχείου |
| [Placeholder](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/placeholder/) { get; set; } | Κείμενο που εμφανίζεται όταν δεν έχει επιλεγεί καμία επιλογή ακόμη |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [SelectedOption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/selectedoption/) { get; set; } | Αριθμός επιλογής που θα επιλεγεί εξ ορισμού |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/clone/)() | Επιστρέφει νέο Αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/equals/#equals_1)(DropdownComponent) | Συγκρίνει το Dropdown component χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/equals/#equals_2)(object) | Συγκρίνει τα Dropdown Components χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/gethashcode/)() | Επιστρέφει τον HashCode του Dropdown Component |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding dropdown components to PDF: [How to add dropdown component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### Δείτε επίσης

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IDropdownComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


