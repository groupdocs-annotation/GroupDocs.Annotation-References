---
title: "Класс SerializableDictionaryTKeyTValue"
second_title: "Справочник API GroupDocs.Annotation для .NET"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue класс. Представляет сериализуемую пользовательскую коллекцию словаря ключей и значений"
type: docs
weight: 1300
url: /ru/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Представляет сериализуемую пользовательскую коллекцию словаря ключей и значений.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Параметр | Описание |
| --- | --- |
| TKey | Тип ключей в словаре. |
| TValue | Тип значений в словаре. |

## Конструкторы

| Имя | Описание |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Инициализирует новый экземпляр класса SerializableDictionary, который пустой, имеет начальную ёмкость по умолчанию и использует сравниватель равенства по умолчанию для типа ключа. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Сериализовать словарь как список пар ключ-значение |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Возвращает XML‑схему коллекции |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Читает данные коллекции из указанного читателя XmlReader |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Записывает данные коллекции в указанный писатель XmlWriter |

### См. также

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


