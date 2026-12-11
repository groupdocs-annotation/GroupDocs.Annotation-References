---
title: "Classe SerializableDictionaryTKeyTValue"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Classe GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue. Rappresenta una collezione di dizionario personalizzato serializzabile di chiavi e valori"
type: docs
weight: 1300
url: /it/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Rappresenta una collezione dizionario personalizzata serializzabile di chiavi e valori.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Parametro | Descrizione |
| --- | --- |
| TKey | Il tipo delle chiavi nel dizionario. |
| TValue | Il tipo dei valori nel dizionario. |

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Inizializza una nuova istanza della classe SerializableDictionary che è vuota, ha la capacità iniziale predefinita e utilizza il comparatore di uguaglianza predefinito per il tipo di chiave. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Serializza il dizionario come un elenco di coppie chiave-valore |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Restituisce lo schema XML della collezione |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Legge i dati della collezione dal lettore XmlReader fornito |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Scrive i dati della collezione nel writer XmlWriter fornito |

### Vedi anche

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


