---
title: "AnnotationType"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Types d'annotation"
type: docs
weight: 10
url: /fr/java/com.groupdocs.annotation.options.export/annotationtype/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.ValueType, com.aspose.ms.System.Enum
```
public final class AnnotationType extends System.Enum
```

Types d'annotation
## Champs

| Champ | Description |
| --- | --- |
| [NONE](#NONE) | Valeur par défaut |
| [AREA](#AREA) | Le type d'annotation de zone qui met en évidence une zone rectangulaire dans la page du document |
| [ARROW](#ARROW) | Le type d'annotation qui dessine une flèche sur la page du document |
| [DISTANCE](#DISTANCE) | Le type d'annotation qui mesure la distance entre les éléments d'une page de document |
| [ELLIPSE](#ELLIPSE) | L'annotation de forme elliptique qui marque des parties du contenu du document |
| [LINK](#LINK) | Le type d'annotation qui représente un hyperlien vers une ressource distante |
| [POINT](#POINT) | Le type d'annotation point qui attache un commentaire à n'importe quel endroit de la page du document |
| [POLYLINE](#POLYLINE) | Le type d'annotation de polyligne qui permet d'ajouter des formes dessinées et des lignes à main levée à une page de document |
| [RESOURCES_REDACTION](#RESOURCES-REDACTION) | Le type d'annotation qui masque le contenu textuel derrière un rectangle noir |
| [TEXT_FIELD](#TEXT-FIELD) | Le type d'annotation de champ texte représente un commentaire textuel à l'intérieur d'un cadre coloré |
| [TEXT_HIGHLIGHT](#TEXT-HIGHLIGHT) | Le type d'annotation qui met en évidence et commente le texte sélectionné |
| [TEXT_REDACTION](#TEXT-REDACTION) | Le type d'annotation qui remplit une partie du texte sélectionné avec un rectangle noir. |
| [TEXT_REPLACEMENT](#TEXT-REPLACEMENT) | Le type d'annotation qui remplace le texte original par un autre fragment de texte fourni |
| [TEXT_STRIKEOUT](#TEXT-STRIKEOUT) | Le type d'annotation qui marque le fragment de texte avec un style barré |
| [TEXT_UNDERLINE](#TEXT-UNDERLINE) | Le type d'annotation qui marque le texte avec un style souligné |
| [WATERMARK](#WATERMARK) | Le type d'annotation qui ajoute un filigrane textuel sur la page du document |
| [IMAGE](#IMAGE) | Le type d'annotation qui ajoute une superposition d'image sur le contenu de la page du document |
| [DROPDOWN](#DROPDOWN) | Le type de composant qui ajoute un composant déroulant pour le document PDF **only** |
| [CHECKBOX](#CHECKBOX) | Le type d'annotation qui ajoute une case à cocher pour le document PDF |
| [BUTTON](#BUTTON) | Le type d'annotation qui ajoute un bouton pour le document PDF |
| [TEXT_SQUIGGLY](#TEXT-SQUIGGLY) | Le type d'annotation qui souligne en zigzag et commente le texte sélectionné |
| [SEARCH_TEXT](#SEARCH-TEXT) | Le type d'annotation qui recherche un fragment de texte dans le document |
| [ALL](#ALL) | Tous |
## Méthodes

| Méthode | Description |
| --- | --- |
| [numbers()](#numbers--) |  |
| [getName(int type)](#getName-int-) |  |
### NONE {#NONE}
```
public static final int NONE
```


Valeur par défaut

### AREA {#AREA}
```
public static final int AREA
```


Le type d'annotation de zone qui met en évidence une zone rectangulaire dans la page du document

### ARROW {#ARROW}
```
public static final int ARROW
```


Le type d'annotation qui dessine une flèche sur la page du document

### DISTANCE {#DISTANCE}
```
public static final int DISTANCE
```


Le type d'annotation qui mesure la distance entre les éléments d'une page de document

### ELLIPSE {#ELLIPSE}
```
public static final int ELLIPSE
```


L'annotation de forme elliptique qui marque des parties du contenu du document

### LINK {#LINK}
```
public static final int LINK
```


Le type d'annotation qui représente un hyperlien vers une ressource distante

### POINT {#POINT}
```
public static final int POINT
```


Le type d'annotation point qui attache un commentaire à n'importe quel endroit de la page du document

### POLYLINE {#POLYLINE}
```
public static final int POLYLINE
```


Le type d'annotation de polyligne qui permet d'ajouter des formes dessinées et des lignes à main levée à une page de document

### RESOURCES_REDACTION {#RESOURCES-REDACTION}
```
public static final int RESOURCES_REDACTION
```


Le type d'annotation qui masque le contenu textuel derrière un rectangle noir

### TEXT_FIELD {#TEXT-FIELD}
```
public static final int TEXT_FIELD
```


Le type d'annotation de champ texte représente un commentaire textuel à l'intérieur d'un cadre coloré

### TEXT_HIGHLIGHT {#TEXT-HIGHLIGHT}
```
public static final int TEXT_HIGHLIGHT
```


Le type d'annotation qui met en évidence et commente le texte sélectionné

### TEXT_REDACTION {#TEXT-REDACTION}
```
public static final int TEXT_REDACTION
```


Le type d'annotation qui remplit une partie du texte sélectionné avec un rectangle noir.

### TEXT_REPLACEMENT {#TEXT-REPLACEMENT}
```
public static final int TEXT_REPLACEMENT
```


Le type d'annotation qui remplace le texte original par un autre fragment de texte fourni

### TEXT_STRIKEOUT {#TEXT-STRIKEOUT}
```
public static final int TEXT_STRIKEOUT
```


Le type d'annotation qui marque le fragment de texte avec un style barré

### TEXT_UNDERLINE {#TEXT-UNDERLINE}
```
public static final int TEXT_UNDERLINE
```


Le type d'annotation qui marque le texte avec un style souligné

### WATERMARK {#WATERMARK}
```
public static final int WATERMARK
```


Le type d'annotation qui ajoute un filigrane textuel sur la page du document

### IMAGE {#IMAGE}
```
public static final int IMAGE
```


Le type d'annotation qui ajoute une superposition d'image sur le contenu de la page du document

### DROPDOWN {#DROPDOWN}
```
public static final int DROPDOWN
```


Le type de composant qui ajoute un composant déroulant pour le document PDF **only**

### CHECKBOX {#CHECKBOX}
```
public static final int CHECKBOX
```


Le type d'annotation qui ajoute une case à cocher pour le document PDF

### BUTTON {#BUTTON}
```
public static final int BUTTON
```


Le type d'annotation qui ajoute un bouton pour le document PDF

### TEXT_SQUIGGLY {#TEXT-SQUIGGLY}
```
public static final int TEXT_SQUIGGLY
```


Le type d'annotation qui souligne en zigzag et commente le texte sélectionné

### SEARCH_TEXT {#SEARCH-TEXT}
```
public static final int SEARCH_TEXT
```


Le type d'annotation qui recherche un fragment de texte dans le document

### ALL {#ALL}
```
public static final int ALL
```


Tous

### numbers() {#numbers--}
```
public static int[] numbers()
```




**Returns:**
int[]
### getName(int type) {#getName-int-}
```
public static String getName(int type)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| type | int |  |

**Returns:**
java.lang.String
