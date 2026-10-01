---
title: "类 SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation 适用于 .NET API 参考"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue 类。表示一个可序列化的键值自定义字典集合"
type: docs
weight: 1300
url: /zh/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

表示一个可序列化的键值对自定义字典集合。

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| 参数 | 描述 |
| --- | --- |
| TKey | 字典中键的类型。 |
| TValue | 字典中值的类型。 |

## 构造函数

| 名称 | 描述 |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | 初始化一个空的 SerializableDictionary 类的新实例，具有默认的初始容量，并使用键类型的默认相等比较器。 |

## 方法

| 名称 | 描述 |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | 将字典序列化为键值对列表 |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | 返回集合的 XML 架构 |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | 从给定的读取器 XmlReader 读取集合数据 |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | 将集合数据写入给定的写入器 XmlWriter |

### 另见

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


