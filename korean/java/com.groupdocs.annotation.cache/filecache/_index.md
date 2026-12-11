---
title: "FileCache"
second_title: "GroupDocs.Annotation for Java API 레퍼런스"
description: "로컬 디스크 캐시를 나타냅니다."
type: docs
weight: 10
url: /ko/java/com.groupdocs.annotation.cache/filecache/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.groupdocs.annotation.cache.ICache](../../com.groupdocs.annotation.cache/icache)
```
public class FileCache implements ICache
```

로컬 디스크 캐시를 나타냅니다.
## 생성자

| 생성자 | 설명 |
| --- | --- |
| [FileCache()](#FileCache--) | 새 인스턴스를 초기화합니다 [FileCache](../../com.groupdocs.annotation.cache/filecache) 클래스. |
| [FileCache(String path)](#FileCache-java.lang.String-) | 새 인스턴스를 초기화합니다 [FileCache](../../com.groupdocs.annotation.cache/filecache) 클래스. |
## 메서드

| 메서드 | 설명 |
| --- | --- |
| [getKeys(String filter)](#getKeys-java.lang.String-) | 파일 이름에 필터가 포함된 모든 파일 이름을 반환합니다. |
| [set(String key, Object value)](#set-java.lang.String-java.lang.Object-) | 데이터를 로컬 디스크에 직렬화합니다. |
### FileCache() {#FileCache--}
```
public FileCache()
```


새 인스턴스를 초기화합니다 [FileCache](../../com.groupdocs.annotation.cache/filecache) 클래스.

### FileCache(String path) {#FileCache-java.lang.String-}
```
public FileCache(String path)
```


새 인스턴스를 초기화합니다 [FileCache](../../com.groupdocs.annotation.cache/filecache) 클래스.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 경로 | java.lang.String | 캐시 데이터가 저장될 경로 |

### getKeys(String filter) {#getKeys-java.lang.String-}
```
public final System.Collections.Generic.IGenericEnumerable<String> getKeys(String filter)
```


파일 이름에 필터가 포함된 모든 파일 이름을 반환합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 필터 | java.lang.String | 사용할 필터입니다. |

**Returns:**
com.aspose.ms.System.Collections.Generic.IGenericEnumerable<java.lang.String> - 파일 이름에 필터가 포함된 파일 이름.
### set(String key, Object value) {#set-java.lang.String-java.lang.Object-}
```
public final void set(String key, Object value)
```


데이터를 로컬 디스크에 직렬화합니다.

**Parameters:**
| 매개변수 | 형식 | 설명 |
| --- | --- | --- |
| 키 | java.lang.String | 캐시 항목에 대한 고유 식별자입니다. |
| 값 | java.lang.Object | 직렬화할 객체입니다. |

