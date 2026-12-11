---
title: "Kelas AnnotationBase"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Kelas GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase. Kelas dasar untuk semua tipe anotasi. Berisi informasi anotasi dasar"
type: docs
weight: 200
url: /id/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

Kelas dasar untuk semua tipe anotasi. Berisi informasi dasar anotasi

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Mendapatkan atau mengatur tanggal pembuatan anotasi |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Mendapatkan atau mengatur pengidentifikasi unik anotasi. Field ini diinkrementasi secara otomatis. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Mendapatkan atau mengatur pesan anotasi |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Nomor halaman tempat anotasi harus berada |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Daftar balasan (komentar) yang terlampir pada anotasi |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Menyimpan keadaan teks sebelumnya. Keadaan sebelum anotasi |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Mendapatkan atau mengatur tipe anotasi |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Mendapatkan atau mengatur penulis anotasi |

## Metode

| Nama | Deskripsi |
| --- | --- |
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | Mengembalikan instance baru dengan nilai yang sama |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | Membandingkan Anotasi Dasar menggunakan metode Equals objek standar |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | Mengembalikan HashCode dari Properti Message, PageNumber, dan Type pada AnnotationBase |

### Lihat Juga

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


