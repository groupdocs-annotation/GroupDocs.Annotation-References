---
title: "Διεπαφή ICache"
second_title: "GroupDocs.Annotation για .NET API Αναφορά"
description: "Διεπαφή GroupDocs.Annotation.Cache.ICache. Ορίζει τις μεθόδους που απαιτούνται για την αποθήκευση της προσωρινής μνήμης του αποδιδόμενου εγγράφου και των πόρων του εγγράφου"
type: docs
weight: 40
url: /el/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Ορίζει τις μεθόδους που απαιτούνται για την αποθήκευση του αποδομένου εγγράφου και της προσωρινής αποθήκευσης πόρων εγγράφου.

```csharp
public interface ICache
```

## Μέθοδοι

| Όνομα | Περιγραφή |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Επιστρέφει όλα τα κλειδιά που ταιριάζουν με το φίλτρο. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Εισάγει μια καταχώρηση στην προσωρινή μνήμη. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Αποκτά την καταχώρηση που σχετίζεται με αυτό το κλειδί εάν υπάρχει. |

### Δείτε επίσης

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


