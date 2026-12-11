---
title: "Класс LinkAnnotation"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Класс GroupDocs.Annotation.Models.AnnotationModels.LinkAnnotation. Представляет свойства аннотации‑ссылки"
type: docs
weight: 650
url: /ru/net/groupdocs.annotation.models.annotationmodels/linkannotation/
---
## LinkAnnotation class

Представляет свойства аннотации ссылки

```csharp
public class LinkAnnotation : AnnotationBase, IEquatable<LinkAnnotation>, ILinkAnnotation
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [LinkAnnotation](linkannotation/)() | Инициализирует новый экземпляр класса `LinkAnnotation`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/backgroundcolor/) { get; set; } | Получает или задает цвет фона аннотации ссылки |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | Получает или задает дату создания аннотации |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/linkannotation/fontcolor/) { get; set; } | Получает или задает цвет текста аннотации ссылки |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | Получает или задает уникальный идентификатор аннотации. Это поле автоинкрементируется. |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | Получает или задает сообщение аннотации |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/linkannotation/opacity/) { get; set; } | Получает или задает непрозрачность аннотации ссылки |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | Номер страницы, где должна находиться аннотация |
| [Points](../../groupdocs.annotation.models.annotationmodels/linkannotation/points/) { get; set; } | Получает или задает координаты аннотации ссылки в виде массива точек |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | Список ответов (комментариев), прикрепленных к аннотации |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | Сохраняет предыдущее состояние текста. Состояние, которое было до аннотирования |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | Получает или задает тип аннотации |
| [Url](../../groupdocs.annotation.models.annotationmodels/linkannotation/url/) { get; set; } | Получает или задает URL ссылки аннотации |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | Получает или задает автора аннотации |

## Методы

| Имя | Описание |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/linkannotation/clone/)() | Возвращает новый экземпляр с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_1)(LinkAnnotation) | Сравнивает аннотацию ссылки, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/linkannotation/equals/#equals_2)(object) | Сравнивает аннотацию ссылки, используя стандартный метод Equals объекта |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/linkannotation/gethashcode/)() | Возвращает HashCode аннотации ссылки |

## Примечания

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding link annotations to documents of various types: [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)

### См. также

* class [AnnotationBase](../annotationbase/)
* interface [ILinkAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


