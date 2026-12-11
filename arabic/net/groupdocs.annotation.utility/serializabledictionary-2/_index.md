---
title: "الفئة SerializableDictionaryTKeyTValue"
second_title: "مرجع API لـ GroupDocs.Annotation لـ .NET"
description: "الفئة GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue. تمثل مجموعة قاموس مخصصة قابلة للتسلسل من المفاتيح والقيم"
type: docs
weight: 1300
url: /ar/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

يمثل مجموعة قاموس مخصصة قابلة للتسلسل تتضمن مفاتيحًا وقيمًا.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| المعامل | الوصف |
| --- | --- |
| TKey | نوع المفاتيح في القاموس. |
| TValue | نوع القيم في القاموس. |

## المُنشئات

| الاسم | الوصف |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | يُهيئ نسخة جديدة من الفئة SerializableDictionary تكون فارغة، وتملك السعة الأولية الافتراضية، وتستخدم المقارن الافتراضي للمساواة لنوع المفتاح. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | تسلسل القاموس كقائمة من أزواج المفتاح-القيمة |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | يرجع مخطط XML للمجموعة |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | يقرأ بيانات المجموعة من القارئ المحدد XmlReader |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | يكتب بيانات المجموعة إلى الكاتب المحدد XmlWriter |

### انظر أيضًا

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


