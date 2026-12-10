---
title: "FileCache"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يمثل ذاكرة تخزين مؤقت محلية على القرص."
type: docs
weight: 10
url: /ar/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

يمثل ذاكرة تخزين مؤقت محلية على القرص.
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [FileCache()](#FileCache--) | يُهيئ نسخة جديدة من الفئة [FileCache](../../com.groupdocs.annotation.cache/filecache). |
| [FileCache(String path)](#FileCache-java.lang.String-) | يُهيئ نسخة جديدة من الفئة [FileCache](../../com.groupdocs.annotation.cache/filecache). |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | يرجع جميع أسماء الملفات التي تحتوي على الفلتر في اسم الملف. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | يسلسل البيانات إلى القرص المحلي. |
### FileCache() {#FileCache--}
```
public FileCache()
```


يُهيئ نسخة جديدة من الفئة [FileCache](../../com.groupdocs.annotation.cache/filecache).

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


يُهيئ نسخة جديدة من الفئة [FileCache](../../com.groupdocs.annotation.cache/filecache).

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| المسار | java.lang.String | المسار حيث سيتم حفظ بيانات التخزين المؤقت |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


يرجع جميع أسماء الملفات التي تحتوي على الفلتر في اسم الملف.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الفلتر | java.lang.String | الفلتر للاستخدام. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - أسماء الملفات التي تحتوي على الفلتر في اسم الملف.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


يسلسل البيانات إلى القرص المحلي.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| المفتاح | java.lang.String | معرف فريد لمدخل التخزين المؤقت. |
| قيمة | java.lang.Object | الكائن لتسلسله. |

