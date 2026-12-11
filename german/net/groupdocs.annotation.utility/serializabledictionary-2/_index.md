---
title: "Klasse SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue Klasse. Stellt eine serialisierbare benutzerdefinierte Wörterbuchsammlung von Schlüsseln und Werten dar"
type: docs
weight: 1300
url: /de/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Stellt eine serialisierbare benutzerdefinierte Wörterbuchsammlung von Schlüsseln und Werten dar.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Parameter | Beschreibung |
| --- | --- |
| TKey | Der Typ der Schlüssel im Wörterbuch. |
| TValue | Der Typ der Werte im Wörterbuch. |

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Initialisiert eine neue Instanz der SerializableDictionary-Klasse, die leer ist, die Standard-Anfangskapazität hat und den Standard-Gleichheitsvergleich für den Schlüsseltyp verwendet. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Serialisiert das Wörterbuch als Liste von Schlüssel-Wert-Paaren |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Gibt das XML-Schema der Sammlung zurück |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Liest Sammlungsdaten vom angegebenen Leser XmlReader |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Schreibt Sammlungsdaten zum angegebenen Schreiber XmlWriter |

### Siehe auch

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


