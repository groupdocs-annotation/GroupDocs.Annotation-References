---
title: "Enum AnnotationType"
second_title: "GroupDocs.Annotation für .NET API-Referenz"
description: "GroupDocs.Annotation.Options.AnnotationType Enum. Aufzählung, die die von GroupDocs.Annotation für .NET unterstützten Annotationsarten beschreibt"
type: docs
weight: 990
url: /de/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Aufzählung, die die von GroupDocs.Annotation für .NET unterstützten Anmerkungstypen beschreibt

```csharp
[Flags]
public enum AnnotationType
```

### Werte

| Name | Wert | Beschreibung |
| --- | --- | --- |
| None | `0` | Standardwert |
| Area | `2` | Der Flächen-Annotierungstyp, der einen rechteckigen Bereich innerhalb der Dokumentenseite hervorhebt |
| Arrow | `4` | Der Annotations-Typ, der einen Pfeil auf der Dokumentenseite zeichnet |
| Distance | `8` | Der Annotations-Typ, der den Abstand zwischen Elementen einer Dokumentenseite misst |
| Ellipse | `10` | Die elliptische Annotation, die Teile des Dokumenteninhalts markiert |
| Link | `20` | Der Anmerkungstyp, der einen Hyperlink zu einer entfernten Ressource darstellt |
| Point | `40` | Der Punkt‑Anmerkungstyp, der einen Kommentar an einer beliebigen Stelle innerhalb einer Dokumentseite anheftet |
| Polyline | `80` | Der Polylinien‑Anmerkungstyp, der das Hinzufügen von Zeichenformen und Freihandlinien zu einer Dokumentseite ermöglicht |
| ResourcesRedaction | `100` | Der Anmerkungstyp, der Textinhalt hinter einem schwarzen Rechteck verbirgt |
| TextField | `200` | Der Textfeld‑Anmerkungstyp stellt einen textlichen Kommentar innerhalb eines farbigen Rahmens dar |
| TextHighlight | `400` | Der Anmerkungstyp, der ausgewählten Text hervorhebt und kommentiert |
| TextRedaction | `800` | Der Anmerkungstyp, der einen Teil des ausgewählten Textes mit einem schwarzen Rechteck füllt. |
| TextReplacement | `1000` | Der Anmerkungstyp, der den Originaltext durch ein anderes bereitgestelltes Textfragment ersetzt |
| TextStrikeout | `2000` | Der Anmerkungstyp, der ein Textfragment mit Durchstreichung formatiert |
| TextUnderline | `4000` | Der Anmerkungstyp, der Text mit Unterstreichung formatiert |
| Watermark | `8000` | Der Anmerkungstyp, der ein textliches Wasserzeichen über die Dokumentseite legt |
| Image | `10000` | Der Anmerkungstyp, der ein Bild‑Overlay über den Inhalt der Dokumentseite legt |
| Dropdown | `20000` | Der Komponententyp, der ein Dropdown‑Element **nur** für PDF‑Dokumente hinzufügt |
| Checkbox | `21000` | Der Anmerkungstyp, der ein Kontrollkästchen für PDF‑Dokumente hinzufügt |
| Button | `22000` | Der Anmerkungstyp, der einen Button für PDF‑Dokumente hinzufügt |
| TextSquiggly | `2500` | Der Anmerkungstyp, der ausgewählten Text mit einer wellenförmigen Linie markiert und kommentiert |
| SearchText | `2700` | Der Anmerkungstyp, der Textfragmente im Dokument sucht |
| All | `7FFFFFFF` | Alle |

## Hinweise

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### Siehe auch

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


