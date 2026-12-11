---
title: "Enum AnnotationType"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "Enum GroupDocs.Annotation.Options.AnnotationType. Enumerasi yang menjelaskan tipe anotasi yang didukung oleh GroupDocs.Annotation untuk .NET"
type: docs
weight: 990
url: /id/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Enumerasi yang menjelaskan jenis anotasi yang didukung oleh GroupDocs.Annotation untuk .NET

```csharp
[Flags]
public enum AnnotationType
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| None | `0` | Nilai default |
| Area | `2` | Tipe anotasi area yang menyoroti area persegi panjang dalam halaman dokumen |
| Arrow | `4` | Tipe anotasi yang menggambar panah pada halaman dokumen |
| Distance | `8` | Tipe anotasi yang mengukur jarak antara elemen pada halaman dokumen |
| Ellipse | `10` | Anotasi berbentuk elips yang menandai bagian-bagian konten dokumen |
| Link | `20` | Tipe anotasi yang mewakili hyperlink ke sumber daya remote |
| Point | `40` | Tipe anotasi titik yang menempelkan komentar ke tempat mana saja dalam halaman dokumen |
| Polyline | `80` | Tipe anotasi polyline yang memungkinkan menambahkan bentuk gambar dan garis bebas ke halaman dokumen |
| ResourcesRedaction | `100` | Tipe anotasi yang menyembunyikan konten teks di balik persegi panjang hitam |
| TextField | `200` | Tipe anotasi bidang teks mewakili komentar teks di dalam bingkai berwarna |
| TextHighlight | `400` | Tipe anotasi yang menyorot dan memberi komentar pada teks yang dipilih |
| TextRedaction | `800` | Tipe anotasi yang mengisi bagian teks yang dipilih dengan persegi panjang hitam. |
| TextReplacement | `1000` | Tipe anotasi yang menggantikan teks asli dengan fragmen teks lain yang disediakan |
| TextStrikeout | `2000` | Tipe anotasi yang menandai fragmen teks dengan gaya coret |
| TextUnderline | `4000` | Tipe anotasi yang menandai teks dengan gaya garis bawah |
| Watermark | `8000` | Tipe anotasi yang menambahkan watermark teks di atas halaman dokumen |
| Image | `10000` | Tipe anotasi yang menambahkan lapisan gambar di atas konten halaman dokumen |
| Dropdown | `20000` | Tipe komponen yang menambahkan komponen dropdown untuk dokumen pdf **hanya** |
| Checkbox | `21000` | Tipe anotasi yang menambahkan kotak centang untuk dokumen pdf |
| Button | `22000` | Tipe anotasi yang menambahkan tombol untuk dokumen pdf |
| TextSquiggly | `2500` | Tipe anotasi yang memberikan garis bergelombang dan komentar pada teks yang dipilih |
| SearchText | `2700` | Tipe anotasi yang mencari fragmen teks dalam dokumen |
| All | `7FFFFFFF` | Semua |

## Catatan

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Lihat Juga

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


