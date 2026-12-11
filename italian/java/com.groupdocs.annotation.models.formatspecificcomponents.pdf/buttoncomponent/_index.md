---
title: "ButtonComponent"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà del pulsante"
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/ibuttoncomponent)
```
public class ButtonComponent extends AnnotationBase implements IButtonComponent
```

Rappresenta le proprietà del pulsante

--------------------

 **Learn more** 

 *  
 *  
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [ButtonComponent()](#ButtonComponent--) | Inizializza una nuova istanza della classe [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getBox()](#getBox--) | Ottiene o imposta la posizione del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Ottiene o imposta la posizione del componente |
| [getStyle()](#getStyle--) | Ottiene o imposta il bordo dell'annotazione |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Ottiene o imposta il bordo dell'annotazione |
| [getBorderWidth()](#getBorderWidth--) | Ottiene o imposta la larghezza del bordo dell'annotazione |
| [setBorderWidth(Integer value)](#setBorderWidth-java.lang.Integer-) | Ottiene o imposta la larghezza del bordo dell'annotazione |
| [getBorderColor()](#getBorderColor--) | Ottiene o imposta il colore del bordo dell'annotazione |
| [setBorderColor(Integer value)](#setBorderColor-java.lang.Integer-) | Ottiene o imposta il colore del bordo dell'annotazione |
| [getAlternateName()](#getAlternateName--) | Ottiene o imposta il nome alternativo del componente. Il nome alternativo è usato come tooltip del campo in Adobe Acrobat. |
| [setAlternateName(String value)](#setAlternateName-java.lang.String-) | Ottiene o imposta il nome alternativo del componente. Il nome alternativo è usato come tooltip del campo in Adobe Acrobat. |
| [getPartialName()](#getPartialName--) | Ottiene o imposta il nome parziale del componente |
| [setPartialName(String value)](#setPartialName-java.lang.String-) | Ottiene o imposta il nome parziale del componente |
| [getNormalCaption()](#getNormalCaption--) | Ottiene o imposta la didascalia normale del componente |
| [setNormalCaption(String value)](#setNormalCaption-java.lang.String-) | Ottiene o imposta la didascalia normale del componente |
| [getRolloverCaption()](#getRolloverCaption--) | Ottiene o imposta la didascalia rollover del pulsante che deve essere visualizzata quando l'utente sposta il cursore nella sua area attiva senza premere il pulsante del mouse. |
| [setRolloverCaption(String value)](#setRolloverCaption-java.lang.String-) | Ottiene o imposta la didascalia rollover del pulsante che deve essere visualizzata quando l'utente sposta il cursore nella sua area attiva senza premere il pulsante del mouse. |
| [getPenColor()](#getPenColor--) | Ottiene o imposta il colore della penna del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Ottiene o imposta il colore della penna del componente |
| [getButtonColor()](#getButtonColor--) | Ottiene o imposta il colore del componente |
| [setButtonColor(Integer value)](#setButtonColor-java.lang.Integer-) | Ottiene o imposta il colore del componente |
| [equals(ButtonComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-) | Confronta i componenti Button utilizzando il metodo Equals di IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Confronta i componenti Button utilizzando il metodo Equals standard dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'hash code del componente Button |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### ButtonComponent() {#ButtonComponent--}
```
public ButtonComponent()
```


Inizializza una nuova istanza della classe [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Ottiene o imposta la posizione del componente

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Ottiene o imposta la posizione del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Ottiene o imposta il bordo dell'annotazione

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Ottiene o imposta il bordo dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### getBorderWidth() {#getBorderWidth--}
```
public final Integer getBorderWidth()
```


Ottiene o imposta la larghezza del bordo dell'annotazione

**Returns:**
java.lang.Integer -
### setBorderWidth(Integer value) {#setBorderWidth-java.lang.Integer-}
```
public final void setBorderWidth(Integer value)
```


Ottiene o imposta la larghezza del bordo dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getBorderColor() {#getBorderColor--}
```
public final Integer getBorderColor()
```


Ottiene o imposta il colore del bordo dell'annotazione

**Returns:**
java.lang.Integer -
### setBorderColor(Integer value) {#setBorderColor-java.lang.Integer-}
```
public final void setBorderColor(Integer value)
```


Ottiene o imposta il colore del bordo dell'annotazione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getAlternateName() {#getAlternateName--}
```
public final String getAlternateName()
```


Ottiene o imposta il nome alternativo del componente. Il nome alternativo è usato come tooltip del campo in Adobe Acrobat.

**Returns:**
java.lang.String -
### setAlternateName(String value) {#setAlternateName-java.lang.String-}
```
public final void setAlternateName(String value)
```


Ottiene o imposta il nome alternativo del componente. Il nome alternativo è usato come tooltip del campo in Adobe Acrobat.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getPartialName() {#getPartialName--}
```
public final String getPartialName()
```


Ottiene o imposta il nome parziale del componente

**Returns:**
java.lang.String -
### setPartialName(String value) {#setPartialName-java.lang.String-}
```
public final void setPartialName(String value)
```


Ottiene o imposta il nome parziale del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getNormalCaption() {#getNormalCaption--}
```
public final String getNormalCaption()
```


Ottiene o imposta la didascalia normale del componente

**Returns:**
java.lang.String -
### setNormalCaption(String value) {#setNormalCaption-java.lang.String-}
```
public final void setNormalCaption(String value)
```


Ottiene o imposta la didascalia normale del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getRolloverCaption() {#getRolloverCaption--}
```
public final String getRolloverCaption()
```


Ottiene o imposta la didascalia rollover del pulsante che deve essere visualizzata quando l'utente sposta il cursore nella sua area attiva senza premere il pulsante del mouse.

**Returns:**
java.lang.String -
### setRolloverCaption(String value) {#setRolloverCaption-java.lang.String-}
```
public final void setRolloverCaption(String value)
```


Ottiene o imposta la didascalia rollover del pulsante che deve essere visualizzata quando l'utente sposta il cursore nella sua area attiva senza premere il pulsante del mouse.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Ottiene o imposta il colore della penna del componente

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Ottiene o imposta il colore della penna del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getButtonColor() {#getButtonColor--}
```
public final Integer getButtonColor()
```


Ottiene o imposta il colore del componente

**Returns:**
java.lang.Integer -
### setButtonColor(Integer value) {#setButtonColor-java.lang.Integer-}
```
public final void setButtonColor(Integer value)
```


Ottiene o imposta il colore del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### equals(ButtonComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.ButtonComponent-}
```
public final boolean equals(ButtonComponent other)
```


Confronta i componenti Button utilizzando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [ButtonComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/buttoncomponent) | L'oggetto ButtonComponent da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Confronta i componenti Button utilizzando il metodo Equals standard dell'oggetto

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| obj | java.lang.Object | L'oggetto da confrontare con l'oggetto corrente |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Restituisce l'hash code del componente Button

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Restituisce una nuova istanza con gli stessi valori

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| toStringStyle | org.apache.commons.lang3.builder.ToStringStyle |  |

**Returns:**
java.lang.String
