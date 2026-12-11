---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar rullgardinskomponentens egenskaper"
type: docs
weight: 12
url: /sv/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Representerar rullgardinskomponentens egenskaper

--------------------

 **Learn more** 

 *  
 *  
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Initierar en ny instans av klassen [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getOptions()](#getOptions--) | Lista med alternativ (rullgardinsobjekt) som ska visas när komponenten klickas |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Lista med alternativ (rullgardinsobjekt) som ska visas när komponenten klickas |
| [getSelectedOption()](#getSelectedOption--) | Antal alternativ som ska väljas som standard |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Antal alternativ som ska väljas som standard |
| [getPlaceholder()](#getPlaceholder--) | Text som visas när inga alternativ har valts ännu |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Text som visas när inga alternativ har valts ännu |
| [getBox()](#getBox--) | Hämtar eller anger komponentens position |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Hämtar eller anger komponentens position |
| [getPenColor()](#getPenColor--) | Hämtar eller anger komponentens pennfärg |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Hämtar eller anger komponentens pennfärg |
| [getPenStyle()](#getPenStyle--) | Hämtar eller anger komponentens pennstil |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Hämtar eller anger komponentens pennstil |
| [getPenWidth()](#getPenWidth--) | Hämtar eller anger komponentens pennbredd |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Hämtar eller anger komponentens pennbredd |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Jämför rullgardinskomponent med IEquatable Equals-metoden |
| [equals(Object obj)](#equals-java.lang.Object-) | Jämför rullgardinskomponenter med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar hashkod för rullgardinskomponenten |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Initierar en ny instans av klassen [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Lista med alternativ (rullgardinsobjekt) som ska visas när komponenten klickas

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Lista med alternativ (rullgardinsobjekt) som ska visas när komponenten klickas

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Antal alternativ som ska väljas som standard

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Antal alternativ som ska väljas som standard

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Text som visas när inga alternativ har valts ännu

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Text som visas när inga alternativ har valts ännu

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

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


Hämtar eller anger komponentens pennfärg

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Hämtar eller anger komponentens pennfärg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Hämtar eller anger komponentens pennstil

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Hämtar eller anger komponentens pennstil

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Hämtar eller anger komponentens pennbredd

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Hämtar eller anger komponentens pennbredd

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Jämför rullgardinskomponent med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | DropdownComponent-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Jämför rullgardinskomponenter med standardobjektets Equals-metod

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


Returnerar hashkod för rullgardinskomponenten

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
