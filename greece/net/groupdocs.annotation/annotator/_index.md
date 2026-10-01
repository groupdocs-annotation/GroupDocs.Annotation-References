---
title: "Κλάση Annotator"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "Κλάση GroupDocs.Annotation.Annotator. Η κλάση Annotator είναι το κεντρικό στοιχείο του API GroupDocs.Annotation, σχεδιασμένο για τη διαχείριση και διευκόλυνση της διαδικασίας σχολιασμού εγγράφων σε διάφορες μορφές. Παρέχει μια απλοποιημένη διεπαφή για την εφαρμογή διαφόρων τύπων σχολίων, καθιστώντας το το κύριο εργαλείο για την ενσωμάτωση λειτουργικότητας σχολιασμού."
type: docs
weight: 10
url: /el/net/groupdocs.annotation/annotator/
---
## Annotator class

Η κλάση 'Annotator' είναι το κεντρικό στοιχείο του API GroupDocs.Annotation, σχεδιασμένο να διαχειρίζεται και να διευκολύνει τη διαδικασία επισήμανσης εγγράφων σε διάφορες μορφές. Παρέχει μια απλοποιημένη διεπαφή για την εφαρμογή διαφόρων τύπων επισήμανσης, καθιστώντας το το κύριο εργαλείο για την ενσωμάτωση της λειτουργικότητας επισήμανσης.

```csharp
public class Annotator : IDisposable
```

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Αρχικοποίηση της κλάσης annotator που αποδέχεται ροή εγγράφου |
| [Annotator](annotator/#constructor_4)(string) | Αρχικοποίηση της κλάσης annotator που αποδέχεται διαδρομή εγγράφου |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Αρχικοποίηση της κλάσης annotator που αποδέχεται ροή εγγράφου και ρυθμίσεις |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Αρχικοποίηση της κλάσης annotator που αποδέχεται ροή εγγράφου και επιλογές |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Αρχικοποίηση της κλάσης annotator που αποδέχεται διαδρομή εγγράφου και ρυθμίσεις |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Αρχικοποίηση της κλάσης annotator που αποδέχεται διαδρομή εγγράφου και επιλογές |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Αρχικοποίηση της κλάσης annotator που αποδέχεται ροή εγγράφου, επιλογές και ρυθμίσεις |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Αρχικοποίηση της κλάσης annotator που αποδέχεται διαδρομή εγγράφου, επιλογές και ρυθμίσεις |

## Ιδιότητες

| Όνομα | Περιγραφή |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Περιέχει διάφορες πληροφορίες σχετικά με το ανεβασμένο έγγραφο |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Αριθμός επεξεργασμένων σελίδων |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Καθορίζει τη γωνία περιστροφής του εγγράφου |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Προσθέτει σημείωση στο έγγραφο |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Προσθέτει συλλογή σημειώσεων σε ένα έγγραφο. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Απόρριψη |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Εξαγωγή σημειώσεων από αρχείο XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Λαμβάνει συλλογές σημειώσεων εγγράφου. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Λαμβάνει συλλογή σημειώσεων εγγράφου ανά τύπο σημείωσης. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Λάβετε σημειώσεις από εκδόσεις. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Λάβετε εκδόσεις. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Εισαγωγή σημειώσεων από έγγραφο σε αρχείο XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Αφαιρεί σημείωση από το έγγραφο. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Αφαιρεί σημείωση από τη λίστα σημειώσεων κατά Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Αφαιρεί συλλογή σημειώσεων από το έγγραφο. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Αφαιρεί συλλογή σημειώσεων από το έγγραφο με τα παρεχόμενα Id σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Αποθηκεύει το έγγραφο μετά την προσθήκη, ενημέρωση ή αφαίρεση σημειώσεων. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Ενημερώνει τη σημείωση εγγράφου κατά Id. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Ενημερώνει τη συλλογή σημειώσεων εγγράφου αντικαθιστώντας την προηγούμενη λίστα με μια νέα |

## Σχόλια

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Δείτε επίσης

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


