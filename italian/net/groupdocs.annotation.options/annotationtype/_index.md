---
title: "Enum AnnotationType"
second_title: "Riferimento API di GroupDocs.Annotation per .NET"
description: "Enum GroupDocs.Annotation.Options.AnnotationType. Enumerazione che descrive i tipi di annotazione supportati da GroupDocs.Annotation per .NET"
type: docs
weight: 990
url: /it/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

Enumerazione che descrive i tipi di annotazione supportati da GroupDocs.Annotation per .NET

```csharp
[Flags]
public enum AnnotationType
```

### Valori

| Nome | Valore | Descrizione |
| --- | --- | --- |
| None | `0` | Valore predefinito |
| Area | `2` | Il tipo di annotazione area che evidenzia un'area rettangolare all'interno della pagina del documento |
| Arrow | `4` | Il tipo di annotazione che disegna una freccia sulla pagina del documento |
| Distance | `8` | Il tipo di annotazione che misura la distanza tra gli elementi di una pagina del documento |
| Ellipse | `10` | L'annotazione di forma ellittica che segna parti del contenuto del documento |
| Link | `20` | Il tipo di annotazione che rappresenta un collegamento ipertestuale a una risorsa remota |
| Point | `40` | Il tipo di annotazione punto che fissa un commento in qualsiasi punto all'interno della pagina del documento |
| Polyline | `80` | Il tipo di annotazione polilinea che consente di aggiungere forme disegnate e linee a mano libera a una pagina del documento |
| ResourcesRedaction | `100` | Il tipo di annotazione che nasconde il contenuto testuale dietro un rettangolo nero |
| TextField | `200` | Il tipo di annotazione campo di testo rappresenta un commento testuale all'interno di una cornice colorata |
| TextHighlight | `400` | Il tipo di annotazione che evidenzia e commenta il testo selezionato |
| TextRedaction | `800` | Il tipo di annotazione che riempie parte del testo selezionato con un rettangolo nero. |
| TextReplacement | `1000` | Il tipo di annotazione che sostituisce il testo originale con un altro frammento di testo fornito |
| TextStrikeout | `2000` | Il tipo di annotazione che segna il frammento di testo con uno stile barrato |
| TextUnderline | `4000` | Il tipo di annotazione che segna il testo con uno stile sottolineato |
| Watermark | `8000` | Il tipo di annotazione che aggiunge una filigrana testuale sopra la pagina del documento |
| Image | `10000` | Il tipo di annotazione che aggiunge una sovrapposizione di immagine sopra il contenuto della pagina del documento |
| Dropdown | `20000` | Il tipo di componente che aggiunge un componente a discesa per il documento pdf **solo** |
| Checkbox | `21000` | Il tipo di annotazione che aggiunge una casella di controllo per il documento pdf |
| Button | `22000` | Il tipo di annotazione che aggiunge un pulsante per il documento pdf |
| TextSquiggly | `2500` | Il tipo di annotazione che aggiunge una sottolineatura ondulata e commenta il testo selezionato |
| SearchText | `2700` | Il tipo di annotazione che ricerca frammenti di testo nel documento |
| All | `7FFFFFFF` | Tutti |

## Osservazioni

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

### Vedi anche

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


