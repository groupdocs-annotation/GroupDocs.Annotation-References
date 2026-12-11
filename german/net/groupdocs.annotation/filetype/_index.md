---
title: "Klasse FileType"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.FileType-Klasse. Informationen über die Datei, wie Typ, Erweiterung usw."
type: docs
weight: 130
url: /de/net/groupdocs.annotation/filetype/
---
## FileType class

Informationen über die Datei, wie Typ, Erweiterung usw.

```csharp
public sealed class FileType : IEquatable<FileType>
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| static [Bmp](../../groupdocs.annotation/filetype/bmp/) { get; } | Bitmap-Bilddatei. |
| static [Doc](../../groupdocs.annotation/filetype/doc/) { get; } | Microsoft-Word-Format. |
| static [Docm](../../groupdocs.annotation/filetype/docm/) { get; } | Microsoft-Word-2007-Makrodatei. |
| static [Docx](../../groupdocs.annotation/filetype/docx/) { get; } | Microsoft-Word-Open-XML-Format. |
| static [Dot](../../groupdocs.annotation/filetype/dot/) { get; } | Microsoft-Word-Dokumentvorlage. |
| static [Dotm](../../groupdocs.annotation/filetype/dotm/) { get; } | Microsoft-Word-Makroaktivierte Dokumentvorlage. |
| static [Dotx](../../groupdocs.annotation/filetype/dotx/) { get; } | Microsoft Word-Vorlage. |
| static [Dwg](../../groupdocs.annotation/filetype/dwg/) { get; } | AutoCAD-Zeichnungsdatenbankdatei. |
| static [Dxf](../../groupdocs.annotation/filetype/dxf/) { get; } | Drawing Exchange Format-Datei. |
| static [Eml](../../groupdocs.annotation/filetype/eml/) { get; } | Datei im MIME-Standard. |
| static [Emlx](../../groupdocs.annotation/filetype/emlx/) { get; } | Dateiformat des Apple Mail.app-Programms. |
| static [Htm](../../groupdocs.annotation/filetype/htm/) { get; } | Hypertext-Markup-Language-Datei. |
| static [Html](../../groupdocs.annotation/filetype/html/) { get; } | Hypertext-Markup-Language-Datei. |
| static [Jpeg](../../groupdocs.annotation/filetype/jpeg/) { get; } | Joint Photographic Experts Group. |
| static [Jpg](../../groupdocs.annotation/filetype/jpg/) { get; } | Joint Photographic Experts Group. |
| static [Odp](../../groupdocs.annotation/filetype/odp/) { get; } | Open Document-Präsentation. |
| static [Ods](../../groupdocs.annotation/filetype/ods/) { get; } | OpenDocument-Tabellendokumentformat |
| static [Odt](../../groupdocs.annotation/filetype/odt/) { get; } | Open Document-Text. |
| static [Pdf](../../groupdocs.annotation/filetype/pdf/) { get; } | Adobe Portable Document-Format. |
| static [Png](../../groupdocs.annotation/filetype/png/) { get; } | Portable Network Graphic-Datei. |
| static [Pps](../../groupdocs.annotation/filetype/pps/) { get; } | Microsoft PowerPoint-Folienpräsentation (Legacy). |
| static [Ppsx](../../groupdocs.annotation/filetype/ppsx/) { get; } | Microsoft PowerPoint-Folienpräsentation. |
| static [Ppt](../../groupdocs.annotation/filetype/ppt/) { get; } | Microsoft PowerPoint-Präsentation. |
| static [Pptx](../../groupdocs.annotation/filetype/pptx/) { get; } | Microsoft PowerPoint Open XML-Präsentation. |
| static [Rtf](../../groupdocs.annotation/filetype/rtf/) { get; } | Rich Text Format-Datei. |
| static [Tif](../../groupdocs.annotation/filetype/tif/) { get; } | Tagged Image-Datei. |
| static [Tiff](../../groupdocs.annotation/filetype/tiff/) { get; } | Tagged Image-Dateiformat |
| static [Unknown](../../groupdocs.annotation/filetype/unknown/) { get; } | Unbekannt. |
| static [Vsd](../../groupdocs.annotation/filetype/vsd/) { get; } | Microsoft Visio VSD-Binärformat. |
| static [Vsdm](../../groupdocs.annotation/filetype/vsdm/) { get; } | Microsoft Visio-Makroaktivierte Zeichnung. |
| static [Vsdx](../../groupdocs.annotation/filetype/vsdx/) { get; } | Microsoft Visio 2013 VSDX-Dateiformat. |
| static [Vss](../../groupdocs.annotation/filetype/vss/) { get; } | Microsoft Visio-Stencil-Datei. |
| static [Vssx](../../groupdocs.annotation/filetype/vssx/) { get; } | Microsoft Visio-Stencil-Datei. |
| static [Vst](../../groupdocs.annotation/filetype/vst/) { get; } | Microsoft Visio VST-Binärvorlagenformat. |
| static [Vstm](../../groupdocs.annotation/filetype/vstm/) { get; } | Microsoft Visio Makro‑aktivierte Zeichenvorlage. |
| static [Vsx](../../groupdocs.annotation/filetype/vsx/) { get; } | Microsoft Visio Stencil‑XML-Datei. |
| static [Xls](../../groupdocs.annotation/filetype/xls/) { get; } | Microsoft Excel Tabellenkalkulationsformat. |
| static [Xlsb](../../groupdocs.annotation/filetype/xlsb/) { get; } | Excel Binärdateiformat |
| static [Xlsm](../../groupdocs.annotation/filetype/xlsm/) { get; } | Microsoft Excel Tabellenkalkulationsmakros-Format |
| static [Xlsx](../../groupdocs.annotation/filetype/xlsx/) { get; } | Microsoft Excel Open‑XML-Tabellenkalkulation. |
| [Extension](../../groupdocs.annotation/filetype/extension/) { get; } | Dateierweiterung |
| [FileFormat](../../groupdocs.annotation/filetype/fileformat/) { get; } | Dateiformat |

## Methoden

| Name | Beschreibung |
| --- | --- |
| static [FromFileNameOrExtension](../../groupdocs.annotation/filetype/fromfilenameorextension/)(string) | Gibt den Dateityp basierend auf Dateinamen oder Erweiterung zurück. |
| [Equals](../../groupdocs.annotation/filetype/equals/#equals)(FileType) | Überprüfung der Gleichwertigkeit von Dateitypen. |
| override [Equals](../../groupdocs.annotation/filetype/equals/#equals_1)(object) | Gleichwertigkeitsprüfung mit Objekt. |
| override [GetHashCode](../../groupdocs.annotation/filetype/gethashcode/)() | Hashcode ermitteln. |
| override [ToString](../../groupdocs.annotation/filetype/tostring/)() | Gibt eine Zeichenkette zurück, die den Dateityp darstellt. |
| static [GetSupportedFileTypes](../../groupdocs.annotation/filetype/getsupportedfiletypes/)() | Unterstützte Dateitypen‑Aufzählung abrufen. |
| [operator ==](../../groupdocs.annotation/filetype/op_equality/) | Operatorüberladung. |
| [operator !=](../../groupdocs.annotation/filetype/op_inequality/) | Operatorüberladung. |

### Siehe auch

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


