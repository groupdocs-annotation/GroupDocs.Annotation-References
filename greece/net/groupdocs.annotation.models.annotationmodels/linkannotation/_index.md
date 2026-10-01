---
title: "Κλάση LinkAnnotation"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "Κλάση GroupDocs.Annotation.Models.AnnotationModels.LinkAnnotation. Αντιπροσωπεύει τις ιδιότητες της σημείωσης συνδέσμου"
type: docs
weight: 650
url: /el/net/groupdocs.annotation.models.annotationmodels/linkannotation/
---
## LinkAnnotation class

Αναπαριστά τις ιδιότητες σχολιασμού συνδέσμου

```csharp
public class LinkAnnotation : AnnotationBase, IEquatable<LinkAnnotation>, ILinkAnnotation
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [LinkAnnotation](linkannotation/)() | Αρχικοποιεί νέα παρουσία της κλάσης `LinkAnnotation`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/backgroundcolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα φόντου της σημείωσης συνδέσμου |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/fontcolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα κειμένου της σημείωσης συνδέσμου |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/linkannotation/opacity/) { get; set; } | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης συνδέσμου |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [Points](../../groupdocs.annotation.models.annotationmodels/linkannotation/points/) { get; set; } | Λαμβάνει ή ορίζει τις συντεταγμένες της σημείωσης συνδέσμου ως πίνακα σημείων |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [Url](../../groupdocs.annotation.models.annotationmodels/linkannotation/url/) { get; set; } | Λαμβάνει ή ορίζει το URL του συνδέσμου της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/linkannotation/clone/)() | Επιστρέφει νέο αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_1)(LinkAnnotation) | Συγκρίνει τη σημείωση συνδέσμου χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_2)(object) | Συγκρίνει τη σημείωση συνδέσμου χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/linkannotation/gethashcode/)() | Επιστρέφει τον HashCode της σημείωσης συνδέσμου |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding link annotations to documents of various types: [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)

### Δείτε επίσης

* class [AnnotationBase](../annotationbase/)
* interface [ILinkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


