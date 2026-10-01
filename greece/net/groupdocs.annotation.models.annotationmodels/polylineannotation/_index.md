---
title: "Κλάση PolylineAnnotation"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "GroupDocs.Annotation.Models.AnnotationModels.PolylineAnnotation κλάση. Αντιπροσωπεύει ιδιότητες σχολίου πολυγραμμής"
type: docs
weight: 670
url: /el/net/groupdocs.annotation.models.annotationmodels/polylineannotation/
---
## PolylineAnnotation class

Αναπαριστά τις ιδιότητες σχολιασμού πολυγραμμής

```csharp
public class PolylineAnnotation : AnnotationBase, IEquatable<PolylineAnnotation>, 
    IPolylineAnnotation
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [PolylineAnnotation](polylineannotation/)() | Αρχικοποιεί νέα παρουσία του [`AreaAnnotation`](../areaannotation/) κλάση. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/polylineannotation/box/) { get; set; } | Λαμβάνει ή ορίζει θέση σχολίου πολυγραμμής |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/polylineannotation/opacity/) { get; set; } | Λαμβάνει ή ορίζει αδιαφάνεια σχολίου πολυγραμμής |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/polylineannotation/pencolor/) { get; set; } | Λαμβάνει ή ορίζει χρώμα στυλό σχολίου πολυγραμμής |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penstyle/) { get; set; } | Λαμβάνει ή ορίζει στυλ στυλό σχολίου πολυγραμμής |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/polylineannotation/penwidth/) { get; set; } | Λαμβάνει ή ορίζει πλάτος στυλό σχολίου πολυγραμμής |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [SvgPath](../../groupdocs.annotation.models.annotationmodels/polylineannotation/svgpath/) { get; set; } | Λαμβάνει ή ορίζει διαδρομή SVG σχολίου πολυγραμμής |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/polylineannotation/clone/)() | Επιστρέφει νέο αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_2)(object) | Συγκρίνει το σχόλιο πολυγραμμής χρησιμοποιώντας τη standard object Equals μέθοδο |
| [Equals](../../groupdocs.annotation.models.annotationmodels/polylineannotation/equals/#equals_1)(PolylineAnnotation) | Συγκρίνει το σχόλιο πολυγραμμής χρησιμοποιώντας τη IEquatable Equals μέθοδο |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/polylineannotation/gethashcode/)() | Επιστρέφει HashCode του σχολίου πολυγραμμής |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding polyline annotations to documents of various types: [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)

### Δείτε επίσης

* class [AnnotationBase](../annotationbase/)
* interface [IPolylineAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipolylineannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


