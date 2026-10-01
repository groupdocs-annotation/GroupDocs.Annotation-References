---
title: "Clase SerializableDictionaryTKeyTValue"
second_title: "Referencia de API de GroupDocs.Annotation for .NET"
description: "Clase GroupDocs.Annotation.Utility.SerializableDictionary2TKeyTValue. Representa una colección de diccionario personalizada serializable de claves y valores"
type: docs
weight: 1300
url: /es/net/groupdocs.annotation.utility/serializabledictionary-2/
---
## SerializableDictionary&lt;TKey,TValue&gt; class

Representa una colección de diccionario personalizada serializable de claves y valores.

```csharp
public class SerializableDictionary<TKey, TValue> : Dictionary<TKey, TValue>, IXmlSerializable
```

| Parámetro | Descripción |
| --- | --- |
| TKey | El tipo de las claves en el diccionario. |
| TValue | El tipo de los valores en el diccionario. |

## Constructores

| Nombre | Descripción |
| --- | --- |
| [SerializableDictionary](serializabledictionary/)() | Inicializa una nueva instancia de la clase SerializableDictionary que está vacía, tiene la capacidad inicial predeterminada y utiliza el comparador de igualdad predeterminado para el tipo de clave. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetObjectData](../../groupdocs.annotation.utility/serializabledictionary-2/getobjectdata/#getobjectdata)(SerializationInfo, StreamingContext) | Serializa el diccionario como una lista de pares clave-valor |
| [GetSchema](../../groupdocs.annotation.utility/serializabledictionary-2/getschema/)() | Devuelve el esquema XML de la colección |
| [ReadXml](../../groupdocs.annotation.utility/serializabledictionary-2/readxml/)(XmlReader) | Lee los datos de la colección del lector XmlReader proporcionado |
| [WriteXml](../../groupdocs.annotation.utility/serializabledictionary-2/writexml/)(XmlWriter) | Escribe los datos de la colección al escritor XmlWriter proporcionado |

### Ver también

* namespace [GroupDocs.Annotation.Utility](../../groupdocs.annotation.utility/)
* assembly [GroupDocs.Annotation](../../)


