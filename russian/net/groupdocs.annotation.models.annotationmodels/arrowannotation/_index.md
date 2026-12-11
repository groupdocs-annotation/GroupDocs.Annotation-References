---
title: "Класс ArrowAnnotation"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Models.AnnotationModels.ArrowAnnotation. Представляет свойства аннотации‑стрелки"
type: docs
weight: 220
url: /ru/net/groupdocs.annotation.models.annotationmodels/arrowannotation/
---
## ArrowAnnotation class

Представляет свойства стрелочной аннотации

```csharp
public class ArrowAnnotation : AnnotationBase, IArrowAnnotation, IEquatable<ArrowAnnotation>
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ArrowAnnotation](arrowannotation/)() | Инициализирует новый экземпляр класса `ArrowAnnotation`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/arrowannotation/box/) { get; set; } | Получает или задает позицию аннотации‑стрелки |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Получает или задает дату создания аннотации |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Получает или задает уникальный идентификатор аннотации. Это поле автоинкрементируется. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Получает или задает сообщение аннотации |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/arrowannotation/opacity/) { get; set; } | Получает или задает непрозрачность аннотации‑стрелки |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Номер страницы, где должна находиться аннотация |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/arrowannotation/pencolor/) { get; set; } | Получает или задает цвет пера аннотации‑стрелки |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penstyle/) { get; set; } | Получает или задает стиль пера аннотации‑стрелки |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/arrowannotation/penwidth/) { get; set; } | Получает или задает толщину пера аннотации‑стрелки |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Список ответов (комментариев), прикрепленных к аннотации |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Сохраняет предыдущее состояние текста. Состояние, которое было до аннотирования |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Получает или задает тип аннотации |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Получает или задает автора аннотации |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/arrowannotation/clone/)() | Возвращает новый экземпляр с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_1)(ArrowAnnotation) | Сравнивает аннотацию области, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/arrowannotation/equals/#equals_2)(object) | Сравнивает аннотацию‑стрелку, используя стандартный метод Equals объекта |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/arrowannotation/gethashcode/)() | Возвращает HashCode аннотации‑стрелки |

## Примечания

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding arrow annotations to documents of various types: [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)

### См. также

* class [AnnotationBase](../annotationbase/)
* interface [IArrowAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iarrowannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


