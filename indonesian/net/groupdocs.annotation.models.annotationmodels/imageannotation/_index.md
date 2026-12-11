---
title: "Kelas ImageAnnotation"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Kelas GroupDocs.Annotation.Models.AnnotationModels.ImageAnnotation. Mewakili properti anotasi gambar"
type: docs
weight: 260
url: /id/net/groupdocs.annotation.models.annotationmodels/imageannotation/
---
## ImageAnnotation class

Mewakili properti anotasi gambar

```csharp
public class ImageAnnotation : AnnotationBase, IAngle, IBox, IEquatable<ImageAnnotation>, IOpacity
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [ImageAnnotation](imageannotation/)() | Menginisialisasi instance baru dari kelas `ImageAnnotation`. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Angle](../../groupdocs.annotation.models.annotationmodels/imageannotation/angle/) { get; set; } | Mendapatkan atau mengatur sudut rotasi anotasi gambar |
| [Box](../../groupdocs.annotation.models.annotationmodels/imageannotation/box/) { get; set; } | Mendapatkan atau mengatur posisi anotasi gambar |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Mendapatkan atau mengatur tanggal pembuatan anotasi |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Mendapatkan atau mengatur pengidentifikasi unik anotasi. Field ini diinkrementasi secara otomatis. |
| [ImageData](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagedata/) { get; set; } | Mendapatkan atau mengatur data anotasi gambar |
| [ImageExtension](../../groupdocs.annotation.models.annotationmodels/imageannotation/imageextension/) { get; } | Mendapatkan ekstensi gambar (png, jpg, svg, dll) |
| [ImagePath](../../groupdocs.annotation.models.annotationmodels/imageannotation/imagepath/) { get; set; } | Mendapatkan atau mengatur jalur anotasi gambar |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Mendapatkan atau mengatur pesan anotasi |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/imageannotation/opacity/) { get; set; } | Mendapatkan atau mengatur opasitas anotasi gambar |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Nomor halaman tempat anotasi harus berada |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Daftar balasan (komentar) yang terlampir pada anotasi |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Menyimpan keadaan teks sebelumnya. Keadaan sebelum anotasi |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Mendapatkan atau mengatur tipe anotasi |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Mendapatkan atau mengatur penulis anotasi |
| [ZIndex](../../groupdocs.annotation.models.annotationmodels/imageannotation/zindex/) { get; set; } | Mendapatkan atau mengatur z-index anotasi gambar. Nilai default adalah 0 |

## Metode

| Nama | Deskripsi |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/imageannotation/clone/)() | Mengembalikan instance baru dengan nilai yang sama |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals |
| [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_1)(ImageAnnotation) | Membandingkan anotasi gambar menggunakan metode Equals dari IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/imageannotation/equals/#equals_2)(object) | Membandingkan anotasi gambar menggunakan metode Equals standar pada objek |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/imageannotation/gethashcode/)() | Mengembalikan HashCode dari Anotasi Gambar |
| [GetImage](../../groupdocs.annotation.models.annotationmodels/imageannotation/getimage/)() | Mendapatkan objek gambar |

## Catatan

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding image annotations to documents of various types: [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Lihat Juga

* class [AnnotationBase](../annotationbase/)
* interface [IAngle](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iangle/)
* interface [IBox](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/ibox/)
* interface [IOpacity](../../groupdocs.annotation.models.annotationmodels.interfaces.properties/iopacity/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


