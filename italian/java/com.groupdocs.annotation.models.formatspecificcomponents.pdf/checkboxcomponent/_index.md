---
title: "CheckBoxComponent"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà della casella di controllo"
type: docs
weight: 11
url: /it/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.ICheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/icheckboxcomponent)
```
public class CheckBoxComponent extends AnnotationBase implements ICheckBoxComponent
```

Rappresenta le proprietà della casella di controllo

--------------------

 **Learn more** 

 *  
 *  
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [CheckBoxComponent()](#CheckBoxComponent--) | Inizializza una nuova istanza della classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getChecked()](#getChecked--) | Ottiene o imposta se il componente è selezionato |
| [setChecked(boolean value)](#setChecked-boolean-) | Ottiene o imposta se il componente è selezionato |
| [getBox()](#getBox--) | Ottiene o imposta la posizione del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Ottiene o imposta la posizione del componente |
| [getPenColor()](#getPenColor--) | Ottiene o imposta il colore del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Ottiene o imposta il colore del componente |
| [getStyle()](#getStyle--) | Ottiene o imposta la casella di stile |
| [setStyle(Byte value)](#setStyle-java.lang.Byte-) | Ottiene o imposta la casella di stile |
| [equals(CheckBoxComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-) | Confronta i componenti CheckBox usando il metodo Equals di IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Confronta i componenti CheckBox usando il metodo Equals standard dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'HashCode del componente CheckBox |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### CheckBoxComponent() {#CheckBoxComponent--}
```
public CheckBoxComponent()
```


Inizializza una nuova istanza della classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getChecked() {#getChecked--}
```
public final boolean getChecked()
```


Ottiene o imposta se il componente è selezionato

**Returns:**
boolean -
### setChecked(boolean value) {#setChecked-boolean-}
```
public final void setChecked(boolean value)
```


Ottiene o imposta se il componente è selezionato

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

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

### getPenColor() {#getPenColor--}
```
public final Integer getPenColor()
```


Ottiene o imposta il colore del componente

**Returns:**
java.lang.Integer -
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Ottiene o imposta il colore del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getStyle() {#getStyle--}
```
public final Byte getStyle()
```


Ottiene o imposta la casella di stile

**Returns:**
java.lang.Byte -
### setStyle(Byte value) {#setStyle-java.lang.Byte-}
```
public final void setStyle(Byte value)
```


Ottiene o imposta la casella di stile

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### equals(CheckBoxComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.CheckBoxComponent-}
```
public final boolean equals(CheckBoxComponent other)
```


Confronta i componenti CheckBox usando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent) | L'oggetto CheckBoxComponent da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Confronta i componenti CheckBox usando il metodo Equals standard dell'oggetto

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


Restituisce l'HashCode del componente CheckBox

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
