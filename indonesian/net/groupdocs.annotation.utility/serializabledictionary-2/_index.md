---
title: "Kelas SerializableDictionaryTKeyTValue"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Kelas GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue. Mewakili koleksi kamus khusus yang dapat diserialisasi berisi kunci dan nilai"
type: docs
weight: 1300
url: /id/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Mewakili koleksi kamus khusus yang dapat diserialisasi berisi kunci dan nilai.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Parameter | Deskripsi |
| --- | --- |
| TKey | Tipe kunci dalam kamus. |
| TValue | Tipe nilai dalam kamus. |

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Menginisialisasi instance baru dari kelas SerializableDictionary yang kosong, memiliki kapasitas awal default, dan menggunakan pembanding kesetaraan default untuk tipe kunci. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Serialisasi kamus sebagai daftar pasangan kunci-nilai |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Mengembalikan Skema XML dari koleksi |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Membaca data koleksi dari XmlReader yang diberikan |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Menulis data koleksi ke XmlWriter yang diberikan |

### Lihat Juga

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


