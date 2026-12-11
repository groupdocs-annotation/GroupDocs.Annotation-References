---
title: "CheckBoxComponent"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar CheckBox-egenskaper"
type: docs
weight: 11
url: /sv/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

Representerar CheckBox-egenskaper

--------------------

 **Learn more** 

 *  
 *  
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | Initierar en ny instans av klassen [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getChecked()](#getChecked--) | Hämtar eller anger om komponenten är markerad |
| [setChecked(boolean value)](#setChecked-boolean-) | Hämtar eller anger om komponenten är markerad |
| [getBox()](#getBox--) | Hämtar eller anger komponentens position |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Hämtar eller anger komponentens position |
| [getPenColor()](#getPenColor--) | Hämtar eller anger komponentens färg |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Hämtar eller anger komponentens färg |
| [getStyle()](#getStyle--) | Hämtar eller anger stilbox |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Hämtar eller anger stilbox |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | Jämför CheckBox-komponenter med IEquatable Equals-metoden |
| [equals(Object obj)](#equals-java.lang.Object-) | Jämför CheckBox-komponenter med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar HashCode för CheckBox-komponenten |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


Initierar en ny instans av klassen [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


Hämtar eller anger om komponenten är markerad

**Returns:**
boolean -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


Hämtar eller anger om komponenten är markerad

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | boolean |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Hämtar eller anger komponentens position

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Hämtar eller anger komponentens position

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Hämtar eller anger komponentens färg

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Hämtar eller anger komponentens färg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Hämtar eller anger stilbox

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Hämtar eller anger stilbox

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


Jämför CheckBox-komponenter med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | CheckBoxComponent-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Jämför CheckBox-komponenter med standardobjektets Equals-metod

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| obj | java.lang.Object | Objektet att jämföra med det aktuella objektet |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Returnerar HashCode för CheckBox-komponenten

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Returnerar en ny instans med samma värden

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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
