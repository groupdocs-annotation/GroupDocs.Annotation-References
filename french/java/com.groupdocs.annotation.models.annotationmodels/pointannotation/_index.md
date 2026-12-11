---
title: "PointAnnotation"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés d'annotation de point"
type: docs
weight: 18
url: /fr/java/com.groupdocs.annotation.models.annotationmodels/pointannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IPointAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/ipointannotation)
```
public class PointAnnotation extends AnnotationBase implements IPointAnnotation
```

Représente les propriétés d'annotation de point
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [PointAnnotation()](#PointAnnotation--) | Initialise une nouvelle instance de la classe [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getBox()](#getBox--) | Obtient ou définit la position de l'annotation |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtient ou définit la position de l'annotation |
| [equals(PointAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-) | Compare les annotations de point en utilisant la méthode Equals de IEquatable |
| [equals(Object o)](#equals-java.lang.Object-) | Compare les annotations de point en utilisant la méthode standard Equals de l'objet |
| [hashCode()](#hashCode--) | Renvoie le HashCode de l'annotation de point |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### PointAnnotation() {#PointAnnotation--}
```
public PointAnnotation()
```


Initialise une nouvelle instance de la classe [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtient ou définit la position de l'annotation

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtient ou définit la position de l'annotation

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### equals(PointAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.PointAnnotation-}
```
public final boolean equals(PointAnnotation other)
```


Compare les annotations de point en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [PointAnnotation](../../com.groupdocs.annotation.models.annotationmodels/pointannotation) | L'objet PointAnnotation à comparer avec l'objet actuel |

**Returns:**
booléen -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Compare les annotations de point en utilisant la méthode standard Equals de l'objet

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


Renvoie le HashCode de l'annotation de point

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
