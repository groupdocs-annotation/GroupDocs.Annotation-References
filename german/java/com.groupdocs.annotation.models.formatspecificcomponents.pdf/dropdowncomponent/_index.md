---
title: "DropdownComponent"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Dropdown-Komponenten-Eigenschaften dar"
type: docs
weight: 12
url: /de/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Stellt Dropdown-Komponenten-Eigenschaften dar

--------------------

 **Learn more** 

 *  
 *  
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Initialisiert eine neue Instanz der Klasse [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getOptions()](#getOptions--) | Liste von Optionen (Dropdown‑Elemente), die angezeigt werden, wenn die Komponente angeklickt wird |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Liste von Optionen (Dropdown‑Elemente), die angezeigt werden, wenn die Komponente angeklickt wird |
| [getSelectedOption()](#getSelectedOption--) | Anzahl der standardmäßig auszuwählenden Option |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Anzahl der standardmäßig auszuwählenden Option |
| [getPlaceholder()](#getPlaceholder--) | Text, der angezeigt wird, wenn noch keine Optionen ausgewählt wurden |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Text, der angezeigt wird, wenn noch keine Optionen ausgewählt wurden |
| [getBox()](#getBox--) | Liest oder setzt die Position der Komponente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Liest oder setzt die Position der Komponente |
| [getPenColor()](#getPenColor--) | Liest oder setzt die Stiftfarbe der Komponente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Liest oder setzt die Stiftfarbe der Komponente |
| [getPenStyle()](#getPenStyle--) | Liest oder setzt den Stiftstil der Komponente |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Liest oder setzt den Stiftstil der Komponente |
| [getPenWidth()](#getPenWidth--) | Liest oder setzt die Stiftbreite der Komponente |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Liest oder setzt die Stiftbreite der Komponente |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Vergleicht Dropdown‑Komponente mithilfe der IEquatable‑Equals‑Methode |
| [equals(Object obj)](#equals-java.lang.Object-) | Vergleicht Dropdown‑Komponenten mithilfe der standardmäßigen Objekt‑Equals‑Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Dropdown‑Komponente zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Initialisiert eine neue Instanz der Klasse [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Liste von Optionen (Dropdown‑Elemente), die angezeigt werden, wenn die Komponente angeklickt wird

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Liste von Optionen (Dropdown‑Elemente), die angezeigt werden, wenn die Komponente angeklickt wird

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Anzahl der standardmäßig auszuwählenden Option

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Anzahl der standardmäßig auszuwählenden Option

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Text, der angezeigt wird, wenn noch keine Optionen ausgewählt wurden

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Text, der angezeigt wird, wenn noch keine Optionen ausgewählt wurden

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Liest oder setzt die Position der Komponente

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Liest oder setzt die Position der Komponente

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Liest oder setzt die Stiftfarbe der Komponente

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Liest oder setzt die Stiftfarbe der Komponente

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Liest oder setzt den Stiftstil der Komponente

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Liest oder setzt den Stiftstil der Komponente

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Liest oder setzt die Stiftbreite der Komponente

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Liest oder setzt die Stiftbreite der Komponente

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Vergleicht Dropdown‑Komponente mithilfe der IEquatable‑Equals‑Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | Das DropdownComponent-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Vergleicht Dropdown‑Komponenten mithilfe der standardmäßigen Objekt‑Equals‑Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| obj | java.lang.Object | Das Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den HashCode der Dropdown‑Komponente zurück

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Gibt eine neue Instanz mit denselben Werten zurück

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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
