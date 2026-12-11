---
title: "Класс Annotator"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Annotator. Класс Annotator является центральным компонентом GroupDocs.Annotation API, предназначенным для управления и облегчения процесса аннотирования документов в различных форматах. Он предоставляет упрощённый интерфейс для применения разнообразных типов аннотаций, делая его основным инструментом для интеграции функциональности аннотирования"
type: docs
weight: 10
url: /ru/net/groupdocs.annotation/annotator/
---
## Annotator class

Класс 'Annotator' является центральным компонентом API GroupDocs.Annotation, разработанным для управления и упрощения процесса аннотирования документов различных форматов. Он предоставляет упрощённый интерфейс для применения разнообразных типов аннотаций, делая его основным инструментом для интеграции функциональности аннотирования.

```csharp
public class Annotator : IDisposable
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Инициализировать класс annotator, принимающий поток документа |
| [Annotator](annotator/#constructor_4)(string) | Инициализировать класс annotator, принимающий путь к документу |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Инициализировать класс annotator, принимающий поток документа и настройки |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Инициализировать класс annotator, принимающий поток документа и параметры |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Инициализировать класс annotator, принимающий путь к документу и настройки |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Инициализировать класс annotator, принимающий путь к документу и параметры |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Инициализировать класс annotator, принимающий поток документа, параметры и настройки |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Инициализировать класс annotator, принимающий путь к документу, параметры и настройки |

## Свойства

| Имя | Описание |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Содержит различную информацию о загруженном документе |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Количество обработанных страниц |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Указывает угол поворота документа |

## Методы

| Имя | Описание |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Добавляет аннотацию к документу |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Добавляет набор аннотаций к документу. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Освободить |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Экспортировать аннотации из XML‑файла. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Получает наборы аннотаций документа. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Получает набор аннотаций документа по типу аннотации. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Получить аннотации из версий. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Получить версии. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Импортировать аннотации из документа в XML‑файл. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Удаляет аннотацию из документа. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Удаляет аннотацию из списка аннотаций по идентификатору. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Удаляет набор аннотаций из документа. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Удаляет набор аннотаций из документа по предоставленным идентификаторам аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Сохраняет документ после добавления, обновления или удаления аннотаций. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Обновляет аннотацию документа по идентификатору. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Обновляет набор аннотаций документа, заменяя предыдущий список новым |

## Примечания

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### См. также

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


