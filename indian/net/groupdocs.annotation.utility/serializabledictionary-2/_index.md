---
title: "क्लास SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue क्लास। कुंजियों और मानों का एक सीरियलाइज़ेबल कस्टम डिक्शनरी संग्रह दर्शाता है"
type: docs
weight: 1300
url: /hi/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

कुंजी और मानों का एक क्रमबद्ध कस्टम शब्दकोश संग्रह दर्शाता है।

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| पैरामीटर | विवरण |
| --- | --- |
| TKey | डिक्शनरी में कुंजियों का प्रकार। |
| TValue | डिक्शनरी में मानों का प्रकार। |

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | एक नया SerializableDictionary क्लास का इंस्टेंस इनिशियलाइज़ करता है जो खाली है, डिफ़ॉल्ट प्रारंभिक क्षमता रखता है, और कुंजी प्रकार के लिए डिफ़ॉल्ट समानता तुलना का उपयोग करता है। |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | डिक्शनरी को कुंजी-मान जोड़े की सूची के रूप में सीरियलाइज़ करें |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | संग्रह का XML स्कीमा लौटाता है |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | दिए गए रीडर XmlReader से संग्रह डेटा पढ़ता है |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | दिए गए राइटर XmlWriter को संग्रह डेटा लिखता है |

### संबंधित देखें

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


