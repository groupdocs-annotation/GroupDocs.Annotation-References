---
title: "Κλάση TextRedactionAnnotation"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "Κλάση GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation. Αντιπροσωπεύει τις ιδιότητες της σημείωσης διαγραφής κειμένου"
type: docs
weight: 740
url: /el/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

Αναπαριστά τις ιδιότητες σχολιασμού διαγραφής κειμένου

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | Αρχικοποιεί νέα παρουσία της κλάσης `TextRedactionAnnotation`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα γραμματοσειράς του κειμένου της σημείωσης διαγραφής |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν ορθογώνια με κείμενο |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | Επιστρέφει νέο αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | Συγκρίνει τη σημείωση διαγραφής κειμένου χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | Συγκρίνει τη σημείωση διαγραφής κειμένου χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | Επιστρέφει το HashCode της σημείωσης διαγραφής κειμένου |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### Δείτε επίσης

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


