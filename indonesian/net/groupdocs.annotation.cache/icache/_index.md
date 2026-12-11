---
title: "Antarmuka ICache"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Antarmuka GroupDocs.Annotation.Cache.ICache. Mendefinisikan metode yang diperlukan untuk menyimpan cache dokumen yang dirender dan sumber daya dokumen."
type: docs
weight: 40
url: /id/net/groupdocs.annotation.cache/icache/
---
## ICache interface

Mendefinisikan metode yang diperlukan untuk menyimpan dokumen yang dirender dan cache sumber daya dokumen.

```csharp
public interface ICache
```

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetKeys](../../groupdocs.annotation.cache/icache/getkeys/)(string) | Mengembalikan semua kunci yang cocok dengan filter. |
| [Set](../../groupdocs.annotation.cache/icache/set/)(string, object) | Menyisipkan entri cache ke dalam cache. |
| [TryGetValue](../../groupdocs.annotation.cache/icache/trygetvalue/)(string, out object) | Mendapatkan entri yang terkait dengan kunci ini jika ada. |

### Lihat Juga

* namespace [GroupDocs.Annotation.Cache](../../groupdocs.annotation.cache/)
* assembly [GroupDocs.Annotation](../../)


