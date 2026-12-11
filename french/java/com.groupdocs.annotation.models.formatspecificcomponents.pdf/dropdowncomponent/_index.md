---
title: "DropdownComponent"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les propriétés du composant déroulant"
type: docs
weight: 12
url: /fr/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Représente les propriétés du composant déroulant

--------------------

 **Learn more** 

 *  
 *  
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Initialise une nouvelle instance de la classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getOptions()](#getOptions--) | Liste des options (éléments déroulants) à afficher lorsque le composant est cliqué |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Liste des options (éléments déroulants) à afficher lorsque le composant est cliqué |
| [getSelectedOption()](#getSelectedOption--) | Nombre d'options à sélectionner par défaut |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Nombre d'options à sélectionner par défaut |
| [getPlaceholder()](#getPlaceholder--) | Texte à afficher lorsqu'aucune option n'a encore été sélectionnée |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Texte à afficher lorsqu'aucune option n'a encore été sélectionnée |
| [getBox()](#getBox--) | Obtient ou définit la position du composant |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Obtient ou définit la position du composant |
| [getPenColor()](#getPenColor--) | Obtient ou définit la couleur du stylo du composant |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Obtient ou définit la couleur du stylo du composant |
| [getPenStyle()](#getPenStyle--) | Obtient ou définit le style du stylo du composant |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Obtient ou définit le style du stylo du composant |
| [getPenWidth()](#getPenWidth--) | Obtient ou définit la largeur du stylo du composant |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Obtient ou définit la largeur du stylo du composant |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Compare le composant Dropdown en utilisant la méthode Equals de IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Compare les composants Dropdown en utilisant la méthode standard Equals de l'objet |
| [hashCode()](#hashCode--) | Renvoie le code de hachage du composant Dropdown |
| [deepClone()](#deepClone--) | Renvoie une nouvelle instance avec les mêmes valeurs |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Initialise une nouvelle instance de la classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Liste des options (éléments déroulants) à afficher lorsque le composant est cliqué

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Liste des options (éléments déroulants) à afficher lorsque le composant est cliqué

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Nombre d'options à sélectionner par défaut

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Nombre d'options à sélectionner par défaut

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Texte à afficher lorsqu'aucune option n'a encore été sélectionnée

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Texte à afficher lorsqu'aucune option n'a encore été sélectionnée

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Obtient ou définit la position du composant

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Obtient ou définit la position du composant

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Obtient ou définit la couleur du stylo du composant

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Obtient ou définit la couleur du stylo du composant

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Obtient ou définit le style du stylo du composant

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Obtient ou définit le style du stylo du composant

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Obtient ou définit la largeur du stylo du composant

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Obtient ou définit la largeur du stylo du composant

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Compare le composant Dropdown en utilisant la méthode Equals de IEquatable

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | L'objet DropdownComponent à comparer avec l'objet actuel |

**Returns:**
booléen -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Compare les composants Dropdown en utilisant la méthode standard Equals de l'objet

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| obj | java.lang.Object | L'objet à comparer avec l'objet actuel |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Renvoie le code de hachage du composant Dropdown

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
