---
title: "FileCache"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "स्थानीय डिस्क कैश का प्रतिनिधित्व करता है।"
type: docs
weight: 10
url: /hi/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

स्थानीय डिस्क कैश का प्रतिनिधित्व करता है।
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [FileCache()](#FileCache--) | नया उदाहरण प्रारंभ करता है [FileCache](../../com.groupdocs.annotation.cache/filecache) क्लास। |
| [FileCache(String path)](#FileCache-java.lang.String-) | नया उदाहरण प्रारंभ करता है [FileCache](../../com.groupdocs.annotation.cache/filecache) क्लास। |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | फ़ाइलनाम में फ़िल्टर शामिल करने वाली सभी फ़ाइल नाम लौटाता है। |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | डेटा को स्थानीय डिस्क पर सीरियलाइज़ करता है। |
### FileCache() {#FileCache--}
```
public FileCache()
```


नया उदाहरण प्रारंभ करता है [FileCache](../../com.groupdocs.annotation.cache/filecache) क्लास।

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


नया उदाहरण प्रारंभ करता है [FileCache](../../com.groupdocs.annotation.cache/filecache) क्लास।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| पथ | java.lang.String | पथ जहाँ कैश डेटा सहेजा जाएगा |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


फ़ाइलनाम में फ़िल्टर शामिल करने वाली सभी फ़ाइल नाम लौटाता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| फ़िल्टर | java.lang.String | उपयोग करने के लिए फ़िल्टर। |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - फ़ाइलनाम में फ़िल्टर शामिल करने वाले फ़ाइल नाम।
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


डेटा को स्थानीय डिस्क पर सीरियलाइज़ करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| कुंजी | java.lang.String | कैश प्रविष्टि के लिए एक अद्वितीय पहचानकर्ता। |
| मान | java.lang.Object | सीरियलाइज़ करने के लिए वस्तु। |

