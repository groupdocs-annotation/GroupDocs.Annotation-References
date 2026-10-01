---
title: "Класс AnnotationBase"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase. Базовый класс для всех типов аннотаций. Содержит базовую информацию об аннотации"
type: docs
weight: 200
url: /ru/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

Базовый класс для всех типов аннотаций. Содержит базовую информацию об аннотации

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## Свойства

| Имя | Описание |
| --- | --- |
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
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | Возвращает новый экземпляр с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | Сравнивает базовые аннотации, используя стандартный метод Equals объекта |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | Возвращает HashCode свойств Message, PageNumber и Type базовой аннотации AnnotationBase |

### См. также

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


