---
title: "Klasse Annotator"
second_title: "GroupDocs.Annotation voor .NET API-referentie"
description: "GroupDocs.Annotation.Annotator class. De Annotator class is het centrale onderdeel van de GroupDocs.Annotation API ontworpen om het documentannotatieproces over verschillende formaten te beheren en te vergemakkelijken. Het biedt een gestroomlijnde interface voor het toepassen van diverse annotatietypen, waardoor het het primaire hulpmiddel is voor het integreren van annotatiefuncties"
type: docs
weight: 10
url: /nl/net/groupdocs.annotation/annotator/
---
## Annotator class

De 'Annotator'-klasse is het centrale onderdeel van de GroupDocs.Annotation API, ontworpen om het documentannotatieproces over verschillende formaten te beheren en te vergemakkelijken. Het biedt een gestroomlijnde interface voor het toepassen van diverse annotatietypen, waardoor het het primaire hulpmiddel is voor het integreren van annotatiefuncties.

```csharp
public class Annotator : IDisposable
```

## Constructors

| Naam | Beschrijving |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Initialiseer annotator class die documentstream accepteert |
| [Annotator](annotator/#constructor_4)(string) | Initialiseer annotator class die documentpad accepteert |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Initialiseer annotator class die documentstream en instellingen accepteert |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Initialiseer annotator class die documentstream en opties accepteert |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Initialiseer annotator class die documentpad en instellingen accepteert |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Initialiseer annotator class die documentpad en opties accepteert |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Initialiseer annotator class die documentstream, opties en instellingen accepteert |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Initialiseer annotator class die documentpad, opties en instellingen accepteert |

## Eigenschappen

| Naam | Beschrijving |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Bevat diverse informatie over het geüploade document |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Aantal verwerkte pagina's |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Specificeert de rotatiehoek van het document |

## Methoden

| Naam | Beschrijving |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Voegt annotatie toe aan document |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Voegt een collectie annotaties toe aan een document. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Vrijgeven |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Exporteer annotaties vanuit XML-bestand. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Haalt collecties van documentannotaties op. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Haalt collectie documentannotaties op op basis van annotatietype. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Haal annotaties op uit versies. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Haal versies op. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Importeer annotaties van document naar XML-bestand. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Verwijdert annotatie uit het document. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Verwijdert annotatie uit annotatielijst op basis van Id. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Verwijdert collectie annotaties uit document. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Verwijdert collectie annotaties uit document op basis van opgegeven annotatie‑ids. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Slaat document op na het toevoegen, bijwerken of verwijderen van annotaties. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Werk documentannotatie bij op basis van id. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Werk collectie documentannotaties bij door de vorige lijst te overschrijven met een nieuwe. |

## Opmerkingen

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Zie ook

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


