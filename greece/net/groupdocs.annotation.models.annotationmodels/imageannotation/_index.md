---
title: "Κλάση ImageAnnotation"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "GroupDocs.Annotation.Models.AnnotationModels.ImageAnnotation κλάση. Αντιπροσωπεύει ιδιότητες σχολίου εικόνας"
type: docs
weight: 260
url: /el/net/groupdocs.annotation.models.annotationmodels/imageannotation/
---
## ImageAnnotation class

Αναπαριστά τις ιδιότητες σχολιασμού εικόνας

```csharp
public class ImageAnnotation : AnnotationBase, IAngle, IBox, IEquatable<ImageAnnotation>, IOpacity
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [ImageAnnotation](imageannotation/)() | Αρχικοποιεί νέα παρουσία του `ImageAnnotation` κλάση. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/imageannotation/angle/) { get; set; } | Λαμβάνει ή ορίζει γωνία περιστροφής σχολίου εικόνας |
| [Box](../../groupdocs.annotation.models.annotationmodels/imageannotation/box/) { get; set; } | Λαμβάνει ή ορίζει θέση σχολίου εικόνας |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [ImageData](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagedata/) { get; set; } | Λαμβάνει ή ορίζει δεδομένα σχολίου εικόνας |
| [ImageExtension](../../groupdocs.annotation.models.annotationmodels/imageannotation/imageextension/) { get; } | Λαμβάνει τις επεκτάσεις εικόνας (png, jpg, svg κλπ) |
| [ImagePath](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagepath/) { get; set; } | Λαμβάνει ή ορίζει διαδρομή σχολίου εικόνας |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/imageannotation/opacity/) { get; set; } | Λαμβάνει ή ορίζει αδιαφάνεια σχολίου εικόνας |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |
| [ZIndex](../../groupdocs.annotation.models.annotationmodels/imageannotation/zindex/) { get; set; } | Λαμβάνει ή ορίζει z-index σχολίου εικόνας. Η προεπιλεγμένη τιμή είναι 0 |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/imageannotation/clone/)() | Επιστρέφει νέο αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_1)(ImageAnnotation) | Συγκρίνει το σχόλιο εικόνας χρησιμοποιώντας τη IEquatable Equals μέθοδο |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_2)(object) | Συγκρίνει το σχόλιο εικόνας χρησιμοποιώντας τη standard object Equals μέθοδο |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/imageannotation/gethashcode/)() | Επιστρέφει το HashCode της Σημείωσης Εικόνας |
| [GetImage](../../groupdocs.annotation.models.annotationmodels/imageannotation/getimage/)() | Λαμβάνει το αντικείμενο εικόνας |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding image annotations to documents of various types: [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Δείτε επίσης

* class [AnnotationBase](../annotationbase/)
* interface [IAngle](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iangle/)
* interface [IBox](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/ibox/)
* interface [IOpacity](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iopacity/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


