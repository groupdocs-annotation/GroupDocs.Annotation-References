---
title: "ICache"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "रेंडर किए गए दस्तावेज़ और दस्तावेज़ संसाधनों के कैश को संग्रहीत करने के लिए आवश्यक विधियों को परिभाषित करता है।"
type: docs
weight: 11
url: /hi/java/com.groupdocs.annotation.cache/icache/
---```
public interface ICache
```

Defines methods required for storing rendered document and document resources cache.
## Methods

| Method | Description |
| --- | --- |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | Inserts a cache entry into the cache. |
| [getKeys(String filter)](#getKeys-java.lang.String-) | Returns all keys matching filter. |
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public abstract void set(String key, Object value)
```


Inserts a cache entry into the cache.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| key | java.lang.String | A unique identifier for the cache entry. |
| value | java.lang.Object | The object to insert. |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public abstract System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


Returns all keys matching filter.

**Parameters:**
| Parameter | Type | Description |
| --- | --- | --- |
| filter | java.lang.String | The filter to use. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - Keys matching the filter.
