---
title: "Класс ResourcesRedactionAnnotation"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "GroupDocs.Annotation.Models.AnnotationModels.ResourcesRedactionAnnotation класс. Представляет свойства аннотации редактирования ресурсов"
type: docs
weight: 690
url: /ru/net/groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/
---
## ResourcesRedactionAnnotation class

Представляет свойства аннотации редактирования ресурсов

```csharp
public class ResourcesRedactionAnnotation : AnnotationBase, 
    IEquatable<ResourcesRedactionAnnotation>, IResourcesRedactionAnnotation
```

## Конструкторы

| Имя | Описание |
| --- | --- |
| [ResourcesRedactionAnnotation](resourcesredactionannotation/)() | Инициализирует новый экземпляр класса `ResourcesRedactionAnnotation`. |

## Свойства

| Имя | Описание |
| --- | --- |
| [Box](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/box/) { get; set; } | Получает или задает позицию аннотации редактирования ресурсов |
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
| override [Clone](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/clone/)() | Возвращает новый экземпляр с теми же значениями |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | Сравнивает базовые аннотации, используя метод Equals из IEquatable |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_2)(object) | Сравнивает аннотацию редактирования ресурсов, используя стандартный метод Equals объекта |
| [Equals](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/equals/#equals_1)(ResourcesRedactionAnnotation) | Сравнивает аннотацию редактирования ресурсов, используя метод Equals из IEquatable |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/resourcesredactionannotation/gethashcode/)() | Возвращает HashCode аннотации редактирования ресурсов |

## Примечания

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding resource redaction annotations to documents of various types: [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)

### См. также

* class [AnnotationBase](../annotationbase/)
* interface [IResourcesRedactionAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iresourcesredactionannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


