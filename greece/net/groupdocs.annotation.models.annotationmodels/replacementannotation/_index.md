---
title: "Κλάση ReplacementAnnotation"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "GroupDocs.Annotation.Models.AnnotationModels.ReplacementAnnotation κλάση. Αντιπροσωπεύει τις ιδιότητες της σημείωσης αντικατάστασης"
type: docs
weight: 680
url: /el/net/groupdocs.annotation.models.annotationmodels/replacementannotation/
---
## ReplacementAnnotation class

Αναπαριστά τις ιδιότητες σχολιασμού αντικατάστασης

```csharp
public class ReplacementAnnotation : AnnotationBase, IEquatable<ReplacementAnnotation>, 
    IReplacementAnnotation
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [ReplacementAnnotation](replacementannotation/)() | Αρχικοποιεί νέο στιγμιότυπο της κλάσης `ReplacementAnnotation`. |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/backgroundcolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα φόντου της σημείωσης αντικατάστασης |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Λαμβάνει ή ορίζει την ημερομηνία δημιουργίας της σημείωσης |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontcolor/) { get; set; } | Λαμβάνει ή ορίζει το χρώμα κειμένου της σημείωσης αντικατάστασης |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontsize/) { get; set; } | Λαμβάνει ή ορίζει το μέγεθος κειμένου της σημείωσης αντικατάστασης |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Λαμβάνει ή ορίζει το μοναδικό αναγνωριστικό της σημείωσης. Αυτό το πεδίο αυξάνεται αυτόματα. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Λαμβάνει ή ορίζει το μήνυμα της σημείωσης |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/replacementannotation/opacity/) { get; set; } | Λαμβάνει ή ορίζει τη διαφάνεια της σημείωσης αντικατάστασης |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Αριθμός σελίδας όπου πρέπει να βρίσκεται η σημείωση |
| [Points](../../groupdocs.annotation.models.annotationmodels/replacementannotation/points/) { get; set; } | Λαμβάνει ή ορίζει τη συλλογή σημείων που περιγράφουν ορθογώνια με κείμενο |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Η λίστα των απαντήσεων (σχολίων) που είναι συνημμένες στη σημείωση |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Αποθηκεύει την προηγούμενη κατάσταση του κειμένου. Κατάσταση που υπήρχε πριν από την επισήμανση |
| [TextToReplace](../../groupdocs.annotation.models.annotationmodels/replacementannotation/texttoreplace/) { get; set; } | Λαμβάνει ή ορίζει το κείμενο με το οποίο θα αντικατασταθεί |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Λαμβάνει ή ορίζει τον τύπο της σημείωσης |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Λαμβάνει ή ορίζει τον συγγραφέα της σημείωσης |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/replacementannotation/clone/)() | Επιστρέφει νέο αντικείμενο με τις ίδιες τιμές |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Συγκρίνει τις Βασικές Σημειώσεις χρησιμοποιώντας τη μέθοδο IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_2)(object) | Συγκρίνει την αντικατάσταση σημείωσης χρησιμοποιώντας τη στάνταρ μέθοδο Equals του αντικειμένου |
| [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_1)(ReplacementAnnotation) | Συγκρίνει την αντικατάσταση σημείωσης χρησιμοποιώντας τη μέθοδο Equals του IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/replacementannotation/gethashcode/)() | Επιστρέφει το HashCode της σημείωσης αντικατάστασης |

## Σχόλια

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding replacement annotations to documents of various types: [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)

### Δείτε επίσης

* class [AnnotationBase](../annotationbase/)
* interface [IReplacementAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ireplacementannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


