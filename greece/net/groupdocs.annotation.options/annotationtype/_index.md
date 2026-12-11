---
title: "Απαρίθμηση AnnotationType"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "GroupDocs.Annotation.Options.AnnotationType απαρίθμηση. Καταγραφή που περιγράφει τους τύπους σχολίων που υποστηρίζονται από το GroupDocs.Annotation για .NET"
type: docs
weight: 990
url: /el/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Απαρίθμηση που περιγράφει τους τύπους σχολίων που υποστηρίζονται από το GroupDocs.Annotation για .NET

```csharp
[Flags]
public enum AnnotationType
```

### Τιμές

| Όνομα | Τιμή | Περιγραφή |
| --- | --- | --- |
| None | `0` | Προεπιλεγμένη τιμή |
| Area | `2` | Ο τύπος σχολίου περιοχής που επισημαίνει ορθογώνια περιοχή μέσα στη σελίδα του εγγράφου |
| Arrow | `4` | Ο τύπος σχολίου που σχεδιάζει ένα βέλος στη σελίδα του εγγράφου |
| Distance | `8` | Ο τύπος σχολίου που μετρά την απόσταση μεταξύ στοιχείων της σελίδας του εγγράφου |
| Ellipse | `10` | Το σχόλιο ελλειπτικού σχήματος που σημειώνει τμήματα του περιεχομένου του εγγράφου |
| Link | `20` | Ο τύπος σημείωσης που αντιπροσωπεύει έναν υπερσύνδεσμο σε απομακρυσμένο πόρο |
| Point | `40` | Ο τύπος σημείωσης σημείου που προσθέτει ένα σχόλιο σε οποιαδήποτε θέση μέσα στη σελίδα του εγγράφου |
| Polyline | `80` | Ο τύπος σημείωσης πολυγραμμής που επιτρέπει την προσθήκη σχημάτων σχεδίασης και ελεύθερων γραμμών σε μια σελίδα εγγράφου |
| ResourcesRedaction | `100` | Ο τύπος σημείωσης που κρύβει το κειμενικό περιεχόμενο πίσω από μαύρο ορθογώνιο |
| TextField | `200` | Ο τύπος σημείωσης πεδίου κειμένου αντιπροσωπεύει ένα κειμενικό σχόλιο μέσα σε χρωματιστό πλαίσιο |
| TextHighlight | `400` | Ο τύπος σημείωσης που επισημαίνει και σχολιάζει το επιλεγμένο κείμενο |
| TextRedaction | `800` | Ο τύπος σημείωσης που γεμίζει μέρος του επιλεγμένου κειμένου με μαύρο ορθογώνιο. |
| TextReplacement | `1000` | Ο τύπος σημείωσης που αντικαθιστά το αρχικό κείμενο με άλλο παρεχόμενο τμήμα κειμένου |
| TextStrikeout | `2000` | Ο τύπος σημείωσης που σημειώνει τμήμα κειμένου με στυλ γραμμής διαγραφής |
| TextUnderline | `4000` | Ο τύπος σημείωσης που υπογραμμίζει το κείμενο με στυλ υπογράμμισης |
| Watermark | `8000` | Ο τύπος σημείωσης που προσθέτει κειμενικό υδατογράφημα πάνω στη σελίδα του εγγράφου |
| Image | `10000` | Ο τύπος σημείωσης που προσθέτει επικάλυψη εικόνας πάνω στο περιεχόμενο της σελίδας του εγγράφου |
| Dropdown | `20000` | Ο τύπος στοιχείου που προσθέτει στοιχείο πτυσσόμενης λίστας για έγγραφο pdf **μόνο** |
| Checkbox | `21000` | Ο τύπος σημείωσης που προσθέτει πλαίσιο ελέγχου για έγγραφο pdf |
| Button | `22000` | Ο τύπος σημείωσης που προσθέτει κουμπί για έγγραφο pdf |
| TextSquiggly | `2500` | Ο τύπος σημείωσης που προσθέτει κυματιστή υπογράμμιση και σχολιάζει το επιλεγμένο κείμενο |
| SearchText | `2700` | Ο τύπος σημείωσης που αναζητά τμήμα κειμένου στο έγγραφο |
| All | `7FFFFFFF` | Όλα |

## Σχόλια

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Δείτε επίσης

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


