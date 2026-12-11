---
title: "TextRedactionAnnotation"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés d'annotation de rédaction de texte"
type: docs
weight: 26
url: /fr/java/com.groupdocs.annotation.models.annotationmodels/textredactionannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ITextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextredactionannotation)
```
public class TextRedactionAnnotation extends AnnotationBase implements ITextRedactionAnnotation
```

Représente les propriétés d'annotation de rédaction de texte
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [TextRedactionAnnotation()](#TextRedactionAnnotation--) | Initialise une nouvelle instance de la classe [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getFontColor()](#getFontColor--) | Obtient ou définit la couleur de police du texte de l'annotation |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Obtient ou définit la couleur de police du texte de l'annotation |
| [getPoints()](#getPoints--) | Obtient ou définit la collection de points qui décrivent des rectangles avec du texte |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Obtient ou définit la collection de points qui décrivent des rectangles avec du texte |
| [equals(TextRedactionAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-) | Compare les annotations de rédaction de texte en utilisant la méthode Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compare les annotations de rédaction de texte en utilisant la méthode standard Equals de l'objet |
| [hashCode()](#hashCode--) | Renvoie le code de hachage de l'annotation de rédaction de texte |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### TextRedactionAnnotation() {#TextRedactionAnnotation--}
```
public TextRedactionAnnotation()
```


Initialise une nouvelle instance de la classe [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation).

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Obtient ou définit la couleur de police du texte de l'annotation

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Obtient ou définit la couleur de police du texte de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Obtient ou définit la collection de points qui décrivent des rectangles avec du texte

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Obtient ou définit la collection de points qui décrivent des rectangles avec du texte

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.List<com.groupdocs.annotation.models.Point> |  |

### equals(TextRedactionAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.TextRedactionAnnotation-}
```
public final boolean equals(TextRedactionAnnotation other)
```


Compare les annotations de rédaction de texte en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [TextRedactionAnnotation](../../com.groupdocs.annotation.models.annotationmodels/textredactionannotation) | L'objet TextRedactionAnnotation à comparer avec l'objet actuel |

**Returns:**
boolean
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compare les annotations de rédaction de texte en utilisant la méthode standard Equals de l'objet

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| o | java.lang.Object | L'objet à comparer avec l'objet actuel |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie le code de hachage de l'annotation de rédaction de texte

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Renvoie une nouvelle instance avec les mêmes valeurs

**Returns:**
java.lang.Object -
### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### toString(ToStringStyle toStringStyle) {#toString-org.apache.commons.lang3.builder.ToStringStyle-}
```
public String toString(ToStringStyle toStringStyle)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
