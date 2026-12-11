---
title: "Класс AreaAnnotation"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Models.AnnotationModels.AreaAnnotation. Представляет свойства аннотации области"
type: docs
weight: 210
url: /ru/net/groupdocs.annotation.models.annotationmodels/areaannotation/
---
## AreaAnnotation class

Представляет свойства аннотации области

```csharp
public class AreaAnnotation : AnnotationBase, IAreaAnnotation, IEquatable<AreaAnnotation>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [AreaAnnotation](areaannotation/)() | Инициализирует новый экземпляр класса `AreaAnnotation`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/backgroundcolor/) { get; set; } | Получает или задает цвет фона аннотации области |
| [Box](../../groupdocs.annotation.models.annotationmodels/areaannotation/box/) { get; set; } | Получает или задает позицию аннотации области |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Получает или задает дату создания аннотации |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Получает или задает уникальный идентификатор аннотации. Это поле автоинкрементируется. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Получает или задает сообщение аннотации |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/areaannotation/opacity/) { get; set; } | Получает или задает непрозрачность аннотации области |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Номер страницы, где должна находиться аннотация |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/areaannotation/pencolor/) { get; set; } | Получает или задает цвет пера аннотации области |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/areaannotation/penstyle/) { get; set; } | Получает или задает стиль пера аннотации области |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/areaannotation/penwidth/) { get; set; } | Получает или задает ширину пера аннотации области |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Список ответов (комментариев), прикрепленных к аннотации |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Сохраняет предыдущее состояние текста. Состояние, которое было до аннотирования |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Получает или задает тип аннотации |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Получает или задает автора аннотации |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/areaannotation/clone/)() | Возвращает новый экземпляр аннотации области с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_1)(AreaAnnotation) | Сравнивает аннотацию области, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/areaannotation/equals/#equals_2)(object) | Сравнивает аннотацию области, используя стандартный метод Equals объекта |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/areaannotation/gethashcode/)() | Возвращает HashCode экземпляра аннотации области |

## Примечания

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding area annotations to documents of various types: [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)

### См. также

* class [AnnotationBase](../annotationbase/)
* interface [IAreaAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iareaannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


