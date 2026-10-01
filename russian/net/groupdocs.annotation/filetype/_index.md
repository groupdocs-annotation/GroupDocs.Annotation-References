---
title: "Класс FileType"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.FileType. Информация о файле, такая как тип, расширение и т.д."
type: docs
weight: 130
url: /ru/net/groupdocs.annotation/filetype/
---
## FileType class

Информация о файле, такая как тип, расширение и т.д.

```csharp
public sealed class FileType : IEquatable<FileType>
```

## Свойства

| Имя | Описание |
| --- | --- |
| static [Bmp](../../groupdocs.annotation/filetype/bmp/) { get; } | Файл растрового изображения. |
| static [Doc](../../groupdocs.annotation/filetype/doc/) { get; } | Формат Microsoft Word. |
| static [Docm](../../groupdocs.annotation/filetype/docm/) { get; } | Файл макросов Microsoft Word 2007. |
| static [Docx](../../groupdocs.annotation/filetype/docx/) { get; } | Формат Microsoft Word Open XML. |
| static [Dot](../../groupdocs.annotation/filetype/dot/) { get; } | Шаблон документа Microsoft Word. |
| static [Dotm](../../groupdocs.annotation/filetype/dotm/) { get; } | Шаблон документа Microsoft Word с поддержкой макросов. |
| static [Dotx](../../groupdocs.annotation/filetype/dotx/) { get; } | Шаблон Microsoft Word. |
| static [Dwg](../../groupdocs.annotation/filetype/dwg/) { get; } | Файл базы данных чертежей AutoCAD. |
| static [Dxf](../../groupdocs.annotation/filetype/dxf/) { get; } | Файл формата обмена чертежами. |
| static [Eml](../../groupdocs.annotation/filetype/eml/) { get; } | Файл в стандарте MIME. |
| static [Emlx](../../groupdocs.annotation/filetype/emlx/) { get; } | Формат файла программы Mail.app от Apple. |
| static [Htm](../../groupdocs.annotation/filetype/htm/) { get; } | Файл Hypertext Markup Language. |
| static [Html](../../groupdocs.annotation/filetype/html/) { get; } | Файл Hypertext Markup Language. |
| static [Jpeg](../../groupdocs.annotation/filetype/jpeg/) { get; } | Joint Photographic Experts Group. |
| static [Jpg](../../groupdocs.annotation/filetype/jpg/) { get; } | Joint Photographic Experts Group. |
| static [Odp](../../groupdocs.annotation/filetype/odp/) { get; } | Презентация Open Document. |
| static [Ods](../../groupdocs.annotation/filetype/ods/) { get; } | Формат документа таблицы OpenDocument |
| static [Odt](../../groupdocs.annotation/filetype/odt/) { get; } | Текстовый документ Open Document. |
| static [Pdf](../../groupdocs.annotation/filetype/pdf/) { get; } | Формат Adobe Portable Document. |
| static [Png](../../groupdocs.annotation/filetype/png/) { get; } | Файл Portable Network Graphic. |
| static [Pps](../../groupdocs.annotation/filetype/pps/) { get; } | Слайд-шоу Microsoft PowerPoint (устаревшее). |
| static [Ppsx](../../groupdocs.annotation/filetype/ppsx/) { get; } | Слайд-шоу Microsoft PowerPoint. |
| static [Ppt](../../groupdocs.annotation/filetype/ppt/) { get; } | Презентация Microsoft PowerPoint. |
| static [Pptx](../../groupdocs.annotation/filetype/pptx/) { get; } | Презентация Microsoft PowerPoint Open XML. |
| static [Rtf](../../groupdocs.annotation/filetype/rtf/) { get; } | Файл Rich Text Format. |
| static [Tif](../../groupdocs.annotation/filetype/tif/) { get; } | Файл Tagged Image. |
| static [Tiff](../../groupdocs.annotation/filetype/tiff/) { get; } | Формат Tagged Image File. |
| static [Unknown](../../groupdocs.annotation/filetype/unknown/) { get; } | Неизвестно. |
| static [Vsd](../../groupdocs.annotation/filetype/vsd/) { get; } | Бинарный формат Microsoft Visio VSD. |
| static [Vsdm](../../groupdocs.annotation/filetype/vsdm/) { get; } | Чертёж Microsoft Visio с поддержкой макросов. |
| static [Vsdx](../../groupdocs.annotation/filetype/vsdx/) { get; } | Формат файла Microsoft Visio 2013 VSDX. |
| static [Vss](../../groupdocs.annotation/filetype/vss/) { get; } | Файл шаблона Microsoft Visio. |
| static [Vssx](../../groupdocs.annotation/filetype/vssx/) { get; } | Файл шаблона Microsoft Visio. |
| static [Vst](../../groupdocs.annotation/filetype/vst/) { get; } | Бинарный шаблонный формат Microsoft Visio VST. |
| static [Vstm](../../groupdocs.annotation/filetype/vstm/) { get; } | Microsoft Visio шаблон чертежа с поддержкой макросов. |
| static [Vsx](../../groupdocs.annotation/filetype/vsx/) { get; } | Файл XML шаблона Microsoft Visio. |
| static [Xls](../../groupdocs.annotation/filetype/xls/) { get; } | Формат электронных таблиц Microsoft Excel. |
| static [Xlsb](../../groupdocs.annotation/filetype/xlsb/) { get; } | Бинарный формат файлов Excel. |
| static [Xlsm](../../groupdocs.annotation/filetype/xlsm/) { get; } | Формат макросов электронных таблиц Microsoft Excel. |
| static [Xlsx](../../groupdocs.annotation/filetype/xlsx/) { get; } | Электронная таблица Microsoft Excel Open XML. |
| [Extension](../../groupdocs.annotation/filetype/extension/) { get; } | Расширение файла |
| [FileFormat](../../groupdocs.annotation/filetype/fileformat/) { get; } | Формат файла |

## Методы

| Имя | Описание |
| --- | --- |
| static [FromFileNameOrExtension](../../groupdocs.annotation/filetype/fromfilenameorextension/)(string) | Вернуть FileType на основе имени файла или расширения. |
| [Equals](../../groupdocs.annotation/filetype/equals/#equals)(FileType) | Проверка эквивалентности типа файла. |
| override [Equals](../../groupdocs.annotation/filetype/equals/#equals_1)(object) | Проверка эквивалентности с объектом. |
| override [GetHashCode](../../groupdocs.annotation/filetype/gethashcode/)() | Получить хеш-код. |
| override [ToString](../../groupdocs.annotation/filetype/tostring/)() | Возвращает строку, представляющую тип файла. |
| static [GetSupportedFileTypes](../../groupdocs.annotation/filetype/getsupportedfiletypes/)() | Получить перечисление поддерживаемых типов файлов. |
| [operator ==](../../groupdocs.annotation/filetype/op_equality/) | Перегрузка оператора. |
| [operator !=](../../groupdocs.annotation/filetype/op_inequality/) | Перегрузка оператора. |

### См. также

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


