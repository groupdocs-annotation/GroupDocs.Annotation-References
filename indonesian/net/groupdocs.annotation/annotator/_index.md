---
title: "Kelas Annotator"
second_title: "Referensi API GroupDocs.Annotation untuk .NET"
description: "GroupDocs.Annotation.Annotator class. Kelas Annotator adalah komponen pusat dari API GroupDocs.Annotation yang dirancang untuk mengelola dan memfasilitasi proses anotasi dokumen di berbagai format. Ia menawarkan antarmuka yang disederhanakan untuk menerapkan berbagai jenis anotasi sehingga menjadi alat utama untuk mengintegrasikan fungsionalitas anotasi"
type: docs
weight: 10
url: /id/net/groupdocs.annotation/annotator/
---
## Annotator class

Class 'Annotator' adalah komponen pusat dari API GroupDocs.Annotation, dirancang untuk mengelola dan memfasilitasi proses anotasi dokumen di berbagai format. Ia menawarkan antarmuka yang disederhanakan untuk menerapkan berbagai jenis anotasi, menjadikannya alat utama untuk mengintegrasikan fungsionalitas anotasi.

```csharp
public class Annotator : IDisposable
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Inisialisasi kelas annotator yang menerima aliran dokumen |
| [Annotator](annotator/#constructor_4)(string) | Inisialisasi kelas annotator yang menerima jalur dokumen |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Inisialisasi kelas annotator yang menerima aliran dokumen dan pengaturan |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Inisialisasi kelas annotator yang menerima aliran dokumen dan opsi |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Inisialisasi kelas annotator yang menerima jalur dokumen dan pengaturan |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Inisialisasi kelas annotator yang menerima jalur dokumen dan opsi |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Inisialisasi kelas annotator yang menerima aliran dokumen, opsi, dan pengaturan |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Inisialisasi kelas annotator yang menerima jalur dokumen, opsi, dan pengaturan |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Berisi berbagai informasi tentang dokumen yang diunggah |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Jumlah halaman yang diproses |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Menentukan sudut rotasi dokumen |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Menambahkan anotasi ke dokumen |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Menambahkan kumpulan anotasi ke dokumen. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Buang |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Ekspor anotasi dari file XML. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Mendapatkan kumpulan anotasi dokumen. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Mendapatkan kumpulan anotasi dokumen berdasarkan tipe anotasi. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Dapatkan anotasi dari versi. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Dapatkan versi. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Impor anotasi dari dokumen ke file XML. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Menghapus anotasi dari dokumen. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Menghapus anotasi dari daftar anotasi berdasarkan Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Menghapus kumpulan anotasi dari dokumen. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Menghapus kumpulan anotasi dari dokumen berdasarkan id anotasi yang diberikan. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Menyimpan dokumen setelah menambahkan, memperbarui, atau menghapus anotasi. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Memperbarui anotasi dokumen berdasarkan id. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Memperbarui kumpulan anotasi dokumen dengan menggantikan daftar sebelumnya dengan yang baru |

## Catatan

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Lihat Juga

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


