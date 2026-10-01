---
title: "Klasse SerializableDictionaryTKeyTValue"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue klasse. Vertegenwoordigt een serialiseerbare aangepaste woordenboekcollectie van sleutels en waarden"
type: docs
weight: 1300
url: /nl/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Stelt een serialiseerbare aangepaste woordenboekcollectie van sleutels en waarden voor.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Parameter | Beschrijving |
| --- | --- |
| TKey | Het type van de sleutels in het woordenboek. |
| TValue | Het type van de waarden in het woordenboek. |

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Initialiseert een nieuw exemplaar van de SerializableDictionary-klasse dat leeg is, de standaard initiële capaciteit heeft en de standaard gelijkheidsvergelijker voor het sleutelftype gebruikt. |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Serialiseer het woordenboek als een lijst van sleutel-waardeparen |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Retourneert XML Scema van de collectie |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Leest verzamelinggegevens van de opgegeven lezer XmlReader |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Schrijft verzamelinggegevens naar de opgegeven schrijver XmlWriter |

### Zie ook

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


