---
title: "Класс PointAnnotation"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Models.AnnotationModels.PointAnnotation. Представляет свойства точечной аннотации"
type: docs
weight: 660
url: /ru/net/groupdocs.annotation.models.annotationmodels/pointannotation/
---
## PointAnnotation class

Представляет свойства аннотации точки

```csharp
public class PointAnnotation : AnnotationBase, IEquatable<PointAnnotation>, IPointAnnotation
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [PointAnnotation](pointannotation/)() | Инициализирует новый экземпляр класса `PointAnnotation`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/pointannotation/box/) { get; set; } | Получает или задает позицию точечной аннотации |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Получает или задает дату создания аннотации |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Получает или задает уникальный идентификатор аннотации. Это поле автоинкрементируется. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Получает или задает сообщение аннотации |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Номер страницы, где должна находиться аннотация |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Список ответов (комментариев), прикрепленных к аннотации |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Сохраняет предыдущее состояние текста. Состояние, которое было до аннотирования |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Получает или задает тип аннотации |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Получает или задает автора аннотации |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/pointannotation/clone/)() | Возвращает новый экземпляр с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_2)(object) | Сравнивает точечную аннотацию, используя стандартный метод Equals объекта |
| [Equals](../../groupdocs.annotation.models.annotationmodels/pointannotation/equals/#equals_1)(PointAnnotation) | Сравнивает точечную аннотацию, используя метод Equals интерфейса IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/pointannotation/gethashcode/)() | Возвращает HashCode аннотации точки |

## Примечания

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding point annotations to documents of various types: [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)

### См. также

* class [AnnotationBase](../annotationbase/)
* interface [IPointAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


