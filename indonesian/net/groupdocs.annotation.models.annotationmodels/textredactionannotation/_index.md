---
title: "Kelas TextRedactionAnnotation"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextRedactionAnnotation kelas. Mewakili properti anotasi redaksi teks"
type: docs
weight: 740
url: /id/net/groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
## TextRedactionAnnotation class

Mewakili properti anotasi penyensoran teks

```csharp
public class TextRedactionAnnotation : AnnotationBase, IEquatable<TextRedactionAnnotation>, 
    ITextRedactionAnnotation
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [TextRedactionAnnotation](textredactionannotation/)() | Menginisialisasi instance baru dari `TextRedactionAnnotation` kelas. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Mendapatkan atau mengatur tanggal pembuatan anotasi |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/fontcolor/) { get; set; } | Mendapatkan atau mengatur warna font teks anotasi redaksi teks |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Mendapatkan atau mengatur pengidentifikasi unik anotasi. Field ini diinkrementasi secara otomatis. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Mendapatkan atau mengatur pesan anotasi |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Nomor halaman tempat anotasi harus berada |
| [Points](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/points/) { get; set; } | Mendapatkan atau mengatur koleksi titik yang menggambarkan persegi panjang dengan teks |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Daftar balasan (komentar) yang terlampir pada anotasi |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Menyimpan keadaan teks sebelumnya. Keadaan sebelum anotasi |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Mendapatkan atau mengatur tipe anotasi |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Mendapatkan atau mengatur penulis anotasi |

## Metode

| Nama | Deskripsi |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/clone/)() | Mengembalikan instance baru dengan nilai yang sama |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Membandingkan Anotasi Dasar menggunakan metode IEquatable Equals |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_2)(object) | Membandingkan anotasi redaksi teks menggunakan metode Equals objek standar |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/equals/#equals_1)(TextRedactionAnnotation) | Membandingkan anotasi redaksi teks menggunakan metode Equals IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textredactionannotation/gethashcode/)() | Mengembalikan HashCode dari anotasi redaksi teks |

## Catatan

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text redaction annotations to documents of various types: [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)

### Lihat Juga

* class [AnnotationBase](../annotationbase/)
* interface [ITextRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


