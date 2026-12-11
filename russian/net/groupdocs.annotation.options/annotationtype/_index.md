---
title: "Перечисление AnnotationType"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "Перечисление GroupDocs.Annotation.Options.AnnotationType. Перечисление, описывающее типы аннотаций, поддерживаемые GroupDocs.Annotation для .NET"
type: docs
weight: 990
url: /ru/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Перечисление, описывающее типы аннотаций, поддерживаемые GroupDocs.Annotation для .NET.

```csharp
[Flags]
public enum AnnotationType
```

### Значения

| Имя | Значение | Описание |
| --- | --- | --- |
| None | `0` | Значение по умолчанию |
| Area | `2` | Тип аннотации области, который выделяет прямоугольную область на странице документа |
| Arrow | `4` | Тип аннотации, который рисует стрелку на странице документа |
| Distance | `8` | Тип аннотации, который измеряет расстояние между элементами страницы документа |
| Ellipse | `10` | Аннотация эллиптической формы, отмечающая части содержимого документа |
| Link | `20` | Тип аннотации, представляющий гиперссылку на удалённый ресурс |
| Point | `40` | Тип точечной аннотации, который прикрепляет комментарий к любой части страницы документа |
| Polyline | `80` | Тип полилинейной аннотации, позволяющий добавлять рисунки фигур и свободные линии на страницу документа |
| ResourcesRedaction | `100` | Тип аннотации, скрывающий текстовое содержимое за чёрным прямоугольником |
| TextField | `200` | Тип аннотации текстового поля представляет текстовый комментарий внутри цветной рамки |
| TextHighlight | `400` | Тип аннотации, который выделяет и комментирует выбранный текст |
| TextRedaction | `800` | Тип аннотации, заполняющий часть выбранного текста чёрным прямоугольником. |
| TextReplacement | `1000` | Тип аннотации, заменяющий оригинальный текст другим предоставленным фрагментом текста |
| TextStrikeout | `2000` | Тип аннотации, отмечающий фрагмент текста стилем зачеркивания |
| TextUnderline | `4000` | Тип аннотации, отмечающий текст стилем подчёркивания |
| Watermark | `8000` | Тип аннотации, добавляющий текстовый водяной знак поверх страницы документа |
| Image | `10000` | Тип аннотации, добавляющий наложение изображения поверх содержимого страницы документа |
| Dropdown | `20000` | Тип компонента, который добавляет выпадающий элемент только для PDF‑документа **only** |
| Checkbox | `21000` | Тип аннотации, добавляющий флажок для PDF‑документа |
| Button | `22000` | Тип аннотации, добавляющий кнопку для PDF‑документа |
| TextSquiggly | `2500` | Тип аннотации, который подчёркивает волнистой линией и комментирует выбранный текст |
| SearchText | `2700` | Тип аннотации, который ищет фрагмент текста в документе |
| All | `7FFFFFFF` | Все |

## Примечания

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### См. также

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


