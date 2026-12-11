---
title: "Classe SerializableDictionaryTKeyTValue"
second_title: "Référence API GroupDocs.Annotation pour .NET"
description: "Classe GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue. Représente une collection de dictionnaire personnalisée sérialisable de clés et de valeurs"
type: docs
weight: 1300
url: /fr/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Représente une collection de dictionnaire personnalisée sérialisable de clés et de valeurs.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Paramètre | Description |
| --- | --- |
| TKey | Le type des clés du dictionnaire. |
| TValue | Le type des valeurs du dictionnaire. |

## Constructeurs

| Nom | Description |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Initialise une nouvelle instance de la classe SerializableDictionary qui est vide, possède la capacité initiale par défaut et utilise le comparateur d'égalité par défaut pour le type de clé. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Sérialiser le dictionnaire sous forme de liste de paires clé-valeur |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Renvoie le schéma XML de la collection |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Lit les données de la collection à partir du lecteur XmlReader fourni |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Écrit les données de la collection dans le writer XmlWriter fourni |

### Voir aussi

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


