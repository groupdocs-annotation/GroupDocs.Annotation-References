---
title: "Kelas PointAnnotation"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Kelas GroupDocs.Annotation.Models.AnnotationModels.PointAnnotation. Mewakili properti anotasi titik"
type: docs
weight: 660
url: /id/net/groupdocs.annotation.models.annotationmodels/pointannotation/
---
## PointAnnotation class

Mewakili properti anotasi titik

```csharp
public class PointAnnotation : AnnotationBase, IEquatable<PointAnnotation>, IPointAnnotation
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [PointAnnotation](pointannotation/)() | Menginisialisasi instance baru dari kelas `PointAnnotation`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/pointannotation/box/) { get; set; } | Mendapatkan atau mengatur posisi anotasi titik |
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
| override [Clone](../../groupdocs.annotation.models.annotationmodels/pointannotation/clone/)() | Mengembalikan instance baru dengan nilai yang sama |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_2)(object) | Membandingkan anotasi titik menggunakan metode Equals objek standar |
| [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_1)(PointAnnotation) | Membandingkan anotasi titik menggunakan metode Equals IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/pointannotation/gethashcode/)() | Mengembalikan HashCode dari anotasi titik |

## Catatan

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding point annotations to documents of various types: [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)

### Lihat Juga

* class [AnnotationBase](../annotationbase/)
* interface [IPointAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


