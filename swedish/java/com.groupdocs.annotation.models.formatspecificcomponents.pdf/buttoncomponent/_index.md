---
title: "ButtonComponent"
second_title: "GroupDocs.Annotation för Java API-referens"
description: "Representerar knappens egenskaper"
type: docs
weight: 10
url: /sv/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

Representerar knappens egenskaper

--------------------

 **Learn more** 

 *  
 *  
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | Initierar en ny instans av klassen [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent). |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [getBox()](#getBox--) | Hämtar eller anger komponentens position |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Hämtar eller anger komponentens position |
| [getStyle()](#getStyle--) | Hämtar eller anger annoteringens kant |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Hämtar eller anger annoteringens kant |
| [getBorderWidth()](#getBorderWidth--) | Hämtar eller anger bredden på annoteringens kant |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | Hämtar eller anger bredden på annoteringens kant |
| [getBorderColor()](#getBorderColor--) | Hämtar eller anger färgen på annoteringens kant |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | Hämtar eller anger färgen på annoteringens kant |
| [getAlternateName()](#getAlternateName--) | Hämtar eller anger komponentens alternativa namn. Det alternativa namnet används som verktygstips för fält i Adobe Acrobat. |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | Hämtar eller anger komponentens alternativa namn. Det alternativa namnet används som verktygstips för fält i Adobe Acrobat. |
| [getPartialName()](#getPartialName--) | Hämtar eller anger komponentens partiella namn |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | Hämtar eller anger komponentens partiella namn |
| [getNormalCaption()](#getNormalCaption--) | Hämtar eller anger komponentens normala rubrik |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | Hämtar eller anger komponentens normala rubrik |
| [getRolloverCaption()](#getRolloverCaption--) | Hämtar eller anger rullningsrubriken för knappen som ska visas när användaren för muspekaren in i dess aktiva område utan att trycka på musknappen. |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | Hämtar eller anger rullningsrubriken för knappen som ska visas när användaren för muspekaren in i dess aktiva område utan att trycka på musknappen. |
| [getPenColor()](#getPenColor--) | Hämtar eller anger komponentens pennfärg |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Hämtar eller anger komponentens pennfärg |
| [getButtonColor()](#getButtonColor--) | Hämtar eller anger komponentens färg |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | Hämtar eller anger komponentens färg |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | Jämför knappkomponenter med IEquatable Equals-metoden |
| [equals(Object obj)](#equals-java.lang.Object-) | Jämför knappkomponenter med standardobjektets Equals-metod |
| [hashCode()](#hashCode--) | Returnerar hashkod för knappkomponenten |
| [deepClone()](#deepClone--) | Returnerar en ny instans med samma värden |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


Initierar en ny instans av klassen [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent).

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

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Hämtar eller anger annoteringens kant

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Hämtar eller anger annoteringens kant

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


Hämtar eller anger bredden på annoteringens kant

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


Hämtar eller anger bredden på annoteringens kant

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


Hämtar eller anger färgen på annoteringens kant

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


Hämtar eller anger färgen på annoteringens kant

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


Hämtar eller anger komponentens alternativa namn. Det alternativa namnet används som verktygstips för fält i Adobe Acrobat.

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


Hämtar eller anger komponentens alternativa namn. Det alternativa namnet används som verktygstips för fält i Adobe Acrobat.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


Hämtar eller anger komponentens partiella namn

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


Hämtar eller anger komponentens partiella namn

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


Hämtar eller anger komponentens normala rubrik

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


Hämtar eller anger komponentens normala rubrik

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


Hämtar eller anger rullningsrubriken för knappen som ska visas när användaren för muspekaren in i dess aktiva område utan att trycka på musknappen.

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


Hämtar eller anger rullningsrubriken för knappen som ska visas när användaren för muspekaren in i dess aktiva område utan att trycka på musknappen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Hämtar eller anger komponentens pennfärg

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Hämtar eller anger komponentens pennfärg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


Hämtar eller anger komponentens färg

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


Hämtar eller anger komponentens färg

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


Jämför knappkomponenter med IEquatable Equals-metoden

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | ButtonComponent-objektet att jämföra med det aktuella objektet |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Jämför knappkomponenter med standardobjektets Equals-metod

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


Returnerar hashkod för knappkomponenten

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
