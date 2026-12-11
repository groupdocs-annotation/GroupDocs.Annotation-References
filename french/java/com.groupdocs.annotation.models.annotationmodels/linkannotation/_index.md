---
title: "LinkAnnotation"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés d'annotation de lien"
type: docs
weight: 17
url: /fr/java/com.groupdocs.annotation.models.annotationmodels/linkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.ILinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ilinkannotation)
```
public class LinkAnnotation extends AnnotationBase implements ILinkAnnotation
```

Représente les propriétés d'annotation de lien
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [LinkAnnotation()](#LinkAnnotation--) | Initialise une nouvelle instance de la classe [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getFontColor()](#getFontColor--) | Obtient ou définit la couleur de police du texte de l'annotation |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Obtient ou définit la couleur de police du texte de l'annotation |
| [getBackgroundColor()](#getBackgroundColor--) | Obtient ou définit la couleur de police du texte de l'annotation |
| [setBackgroundColor(Integer value)](#setBackgroundColor-java.lang.Integer-) | Obtient ou définit la couleur de police du texte de l'annotation |
| [getOpacity()](#getOpacity--) | Obtient ou définit l'opacité de l'annotation |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Obtient ou définit l'opacité de l'annotation |
| [getPoints()](#getPoints--) | Coordonnées |
| [setPoints(List<Point> value)](#setPoints-java.util.List-com.groupdocs.annotation.models.Point--) | Coordonnées |
| [getUrl()](#getUrl--) | Obtient ou définit l'URL du lien d'annotation |
| [setUrl(String value)](#setUrl-java.lang.String-) | Obtient ou définit l'URL du lien d'annotation |
| [equals(LinkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-) | Compare les annotations de lien en utilisant la méthode Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compare les annotations de lien en utilisant la méthode Equals standard de l'objet |
| [hashCode()](#hashCode--) | Renvoie le HashCode de l'annotation de lien |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### LinkAnnotation() {#LinkAnnotation--}
```
public LinkAnnotation()
```


Initialise une nouvelle instance de la classe [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation).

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

### getBackgroundColor() {#getBackgroundColor--}
```
public final Integer getBackgroundColor()
```


Obtient ou définit la couleur de police du texte de l'annotation

**Returns:**
java.lang.Integer -
### setBackgroundColor(Integer value) {#setBackgroundColor-java.lang.Integer-}
```
public final void setBackgroundColor(Integer value)
```


Obtient ou définit la couleur de police du texte de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Obtient ou définit l'opacité de l'annotation

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Obtient ou définit l'opacité de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Double |  |

### getPoints() {#getPoints--}
```
public final List<Point> getPoints()
```


Coordonnées

**Returns:**
java.util.List<com.groupdocs.annotation.models.Point> -
### setPoints(List<Point> value) {#setPoints-java.util.List-com.groupdocs.annotation.models.Point--}
```
public final void setPoints(List<Point> value)
```


Coordonnées

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.List<com.groupdocs.annotation.models.Point> |  |

### getUrl() {#getUrl--}
```
public final String getUrl()
```


Obtient ou définit l'URL du lien d'annotation

**Returns:**
java.lang.String -
### setUrl(String value) {#setUrl-java.lang.String-}
```
public final void setUrl(String value)
```


Obtient ou définit l'URL du lien d'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### equals(LinkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.LinkAnnotation-}
```
public final boolean equals(LinkAnnotation other)
```


Compare les annotations de lien en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [LinkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/linkannotation) | L'objet LinkAnnotation à comparer avec l'objet actuel |

**Returns:**
booléen -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compare les annotations de lien en utilisant la méthode Equals standard de l'objet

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


Renvoie le HashCode de l'annotation de lien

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
