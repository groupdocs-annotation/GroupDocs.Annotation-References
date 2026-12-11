---
title: "FileCache"
second_title: "GroupDocs.Annotation για Java αναφορά API"
description: "Αντιπροσωπεύει μια τοπική προσωρινή μνήμη στο δίσκο."
type: docs
weight: 10
url: /el/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

Αντιπροσωπεύει μια τοπική προσωρινή μνήμη στο δίσκο.
## Κατασκευαστές

| Κατασκευαστής | Περιγραφή |
| --- | --- |
| [FileCache()](#FileCache--) | Αρχικοποιεί νέα παρουσία της κλάσης [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | Αρχικοποιεί νέα παρουσία της κλάσης [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## Μέθοδοι

| Μέθοδος | Περιγραφή |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Επιστρέφει όλα τα ονόματα αρχείων που περιέχουν το φίλτρο στο όνομα αρχείου. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Σειριοποιεί τα δεδομένα στον τοπικό δίσκο. |
### FileCache() {#FileCache--}
```
public FileCache()
```


Αρχικοποιεί νέα παρουσία της κλάσης [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


Αρχικοποιεί νέα παρουσία της κλάσης [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| διαδρομή | java.lang.String | Διαδρομή όπου θα αποθηκευτούν τα δεδομένα της κρυφής μνήμης |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Επιστρέφει όλα τα ονόματα αρχείων που περιέχουν το φίλτρο στο όνομα αρχείου.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| φίλτρο | java.lang.String | Το φίλτρο προς χρήση. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Ονόματα αρχείων που περιέχουν το φίλτρο στο όνομα αρχείου.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


Σειριοποιεί τα δεδομένα στον τοπικό δίσκο.

**Parameters:**
| Παράμετρος | Τύπος | Περιγραφή |
| --- | --- | --- |
| κλειδί | java.lang.String | Ένα μοναδικό αναγνωριστικό για την καταχώρηση της κρυφής μνήμης. |
| τιμή | java.lang.Object | Το αντικείμενο προς σειριοποίηση. |

