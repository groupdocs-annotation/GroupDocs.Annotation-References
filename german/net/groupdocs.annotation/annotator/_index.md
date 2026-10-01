---
title: "Klasse Annotator"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Annotator Klasse. Die Annotator‑Klasse ist die zentrale Komponente der GroupDocs.Annotation API, die entwickelt wurde, um den Dokumenten‑Anmerkungsprozess über verschiedene Formate hinweg zu verwalten und zu erleichtern. Sie bietet eine vereinfachte Schnittstelle zum Anwenden verschiedener Anmerkungstypen und ist das primäre Werkzeug zur Integration von Anmerkungsfunktionen"
type: docs
weight: 10
url: /de/net/groupdocs.annotation/annotator/
---
## Annotator class

Die Klasse 'Annotator' ist die zentrale Komponente der GroupDocs.Annotation API, die entwickelt wurde, um den Dokumentannotationsprozess über verschiedene Formate hinweg zu verwalten und zu erleichtern. Sie bietet eine vereinfachte Schnittstelle zum Anwenden verschiedener Annotationsarten und ist das primäre Werkzeug zur Integration von Annotationsfunktionen.

```csharp
public class Annotator : IDisposable
```

## Konstruktoren

| Name | Beschreibung |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Stream akzeptiert |
| [Annotator](annotator/#constructor_4)(string) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Pfad akzeptiert |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Stream und Einstellungen akzeptiert |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Stream und Optionen akzeptiert |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Pfad und Einstellungen akzeptiert |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Pfad und Optionen akzeptiert |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Stream, Optionen und Einstellungen akzeptiert |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | Initialisiere die Annotator‑Klasse, die einen Dokumenten‑Pfad, Optionen und Einstellungen akzeptiert |

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | Enthält verschiedene Informationen über das hochgeladene Dokument |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | Anzahl der verarbeiteten Seiten |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | Gibt den Rotationswinkel des Dokuments an |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | Fügt dem Dokument eine Anmerkung hinzu |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | Fügt dem Dokument eine Sammlung von Anmerkungen hinzu. |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | Freigeben |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | Exportiert Anmerkungen aus einer XML-Datei. |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | Ruft Sammlungen von Dokumenten-Anmerkungen ab. |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | Ruft eine Sammlung von Dokumenten-Anmerkungen nach Anmerkungstyp ab. |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | Ruft Anmerkungen aus Versionen ab. |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | Ruft Versionen ab. |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | Importiert Anmerkungen aus dem Dokument in eine XML-Datei. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | Entfernt die Anmerkung aus dem Dokument. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | Entfernt die Anmerkung aus der Anmerkungsliste nach ID. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | Entfernt eine Sammlung von Anmerkungen aus dem Dokument. |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | Entfernt eine Sammlung von Anmerkungen aus dem Dokument anhand der bereitgestellten Anmerkungs-IDs. |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | Speichert das Dokument nach dem Hinzufügen, Aktualisieren oder Entfernen von Anmerkungen. |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | Aktualisiert die Dokumenten-Anmerkung nach ID. |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | Aktualisiert die Sammlung von Dokumenten-Anmerkungen, indem die vorherige Liste durch eine neue ersetzt wird |

## Hinweise

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### Siehe auch

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


