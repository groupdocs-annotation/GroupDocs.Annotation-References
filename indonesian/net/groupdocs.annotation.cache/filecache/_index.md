---
title: "Kelas FileCache"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Kelas GroupDocs.Annotation.Cache.FileCache. Kelas yang memungkinkan bekerja dengan cache lokal di disk"
type: docs
weight: 30
url: /id/net/groupdocs.annotation.cache/filecache/
---
## FileCache class

Kelas yang memungkinkan bekerja dengan cache lokal di disk.

```csharp
public class FileCache : ICache
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [FileCache](filecache/#constructor)() | Menginisialisasi instance baru dari kelas `FileCache`. |
| [FileCache](filecache/#constructor_1)(string) | Menginisialisasi instance baru dari kelas `FileCache`. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/filecache/getkeys/)(string) | Mengembalikan semua nama file yang mengandung filter dalam nama file. |
| [Set](../../groupdocs.annotation.cache/filecache/set/)(string, object) | Menyerialkan data ke disk lokal. |
| [TryGetValue](../../groupdocs.annotation.cache/filecache/trygetvalue/)(string, out object) | Mendeserialkan data yang terkait dengan kunci ini jika ada. |

### Lihat Juga

* interface [ICache](../icache/)
* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


