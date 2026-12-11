---
title: "Κλάση SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue κλάση. Αντιπροσωπεύει μια σειριοποιήσιμη προσαρμοσμένη συλλογή λεξικού κλειδιών και τιμών"
type: docs
weight: 1300
url: /el/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Αναπαριστά μια σειριοποιήσιμη προσαρμοσμένη συλλογή λεξικού κλειδιών και τιμών.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Παράμετρος | Περιγραφή |
| --- | --- |
| TKey | Ο τύπος των κλειδιών στο λεξικό. |
| TValue | Ο τύπος των τιμών στο λεξικό. |

## Κατασκευαστές

| Όνομα | Περιγραφή |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Αρχικοποιεί μια νέα παρουσία της κλάσης SerializableDictionary που είναι κενή, έχει την προεπιλεγμένη αρχική χωρητικότητα και χρησιμοποιεί τον προεπιλεγμένο συγκριτή ισότητας για τον τύπο του κλειδιού. |

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Σειριοποιεί το λεξικό ως λίστα ζευγών κλειδιού-τιμής |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Επιστρέφει το σχήμα XML της συλλογής |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Διαβάζει τα δεδομένα της συλλογής από τον δεδομένο αναγνώστη XmlReader |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Γράφει τα δεδομένα της συλλογής στον δεδομένο συγγραφέα XmlWriter |

### Δείτε επίσης

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


