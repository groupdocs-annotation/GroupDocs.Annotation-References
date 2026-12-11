---
title: "DropdownComponent"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Rappresenta le proprietà del componente a discesa"
type: docs
weight: 12
url: /it/java/com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces.IDropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent)
```
public class DropdownComponent extends AnnotationBase implements IDropdownComponent
```

Rappresenta le proprietà del componente a discesa

--------------------

 **Learn more** 

 *  
 *  
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [DropdownComponent()](#DropdownComponent--) | Inizializza una nuova istanza della classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent). |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [getOptions()](#getOptions--) | Elenco di opzioni (elementi a discesa) da mostrare quando il componente viene cliccato |
| [setOptions(List<String> value)](#setOptions-java.util.List-java.lang.String--) | Elenco di opzioni (elementi a discesa) da mostrare quando il componente viene cliccato |
| [getSelectedOption()](#getSelectedOption--) | Numero dell'opzione da selezionare per impostazione predefinita |
| [setSelectedOption(Integer value)](#setSelectedOption-java.lang.Integer-) | Numero dell'opzione da selezionare per impostazione predefinita |
| [getPlaceholder()](#getPlaceholder--) | Testo da mostrare quando non è ancora stata selezionata alcuna opzione |
| [setPlaceholder(String value)](#setPlaceholder-java.lang.String-) | Testo da mostrare quando non è ancora stata selezionata alcuna opzione |
| [getBox()](#getBox--) | Ottiene o imposta la posizione del componente |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Ottiene o imposta la posizione del componente |
| [getPenColor()](#getPenColor--) | Ottiene o imposta il colore della penna del componente |
| [setPenColor(Integer value)](#setPenColor-java.lang.Integer-) | Ottiene o imposta il colore della penna del componente |
| [getPenStyle()](#getPenStyle--) | Ottiene o imposta lo stile della penna del componente |
| [setPenStyle(Byte value)](#setPenStyle-java.lang.Byte-) | Ottiene o imposta lo stile della penna del componente |
| [getPenWidth()](#getPenWidth--) | Ottiene o imposta la larghezza della penna del componente |
| [setPenWidth(Byte value)](#setPenWidth-java.lang.Byte-) | Ottiene o imposta la larghezza della penna del componente |
| [equals(DropdownComponent other)](#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-) | Confronta il componente Dropdown utilizzando il metodo Equals di IEquatable |
| [equals(Object obj)](#equals-java.lang.Object-) | Confronta i componenti Dropdown utilizzando il metodo Equals standard dell'oggetto |
| [hashCode()](#hashCode--) | Restituisce l'hash code del componente Dropdown |
| [deepClone()](#deepClone--) | Restituisce una nuova istanza con gli stessi valori |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### DropdownComponent() {#DropdownComponent--}
```
public DropdownComponent()
```


Inizializza una nuova istanza della classe [CheckBoxComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/checkboxcomponent).

### getOptions() {#getOptions--}
```
public final List<String> getOptions()
```


Elenco di opzioni (elementi a discesa) da mostrare quando il componente viene cliccato

**Returns:**
java.util.List<java.lang.String> -
### setOptions(List<String> value) {#setOptions-java.util.List-java.lang.String--}
```
public final void setOptions(List<String> value)
```


Elenco di opzioni (elementi a discesa) da mostrare quando il componente viene cliccato

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.util.List<java.lang.String> |  |

### getSelectedOption() {#getSelectedOption--}
```
public final Integer getSelectedOption()
```


Numero dell'opzione da selezionare per impostazione predefinita

**Returns:**
java.lang.Integer
### setSelectedOption(Integer value) {#setSelectedOption-java.lang.Integer-}
```
public final void setSelectedOption(Integer value)
```


Numero dell'opzione da selezionare per impostazione predefinita

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getPlaceholder() {#getPlaceholder--}
```
public final String getPlaceholder()
```


Testo da mostrare quando non è ancora stata selezionata alcuna opzione

**Returns:**
java.lang.String
### setPlaceholder(String value) {#setPlaceholder-java.lang.String-}
```
public final void setPlaceholder(String value)
```


Testo da mostrare quando non è ancora stata selezionata alcuna opzione

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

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


Ottiene o imposta il colore della penna del componente

**Returns:**
java.lang.Integer
### setPenColor(Integer value) {#setPenColor-java.lang.Integer-}
```
public final void setPenColor(Integer value)
```


Ottiene o imposta il colore della penna del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Integer |  |

### getPenStyle() {#getPenStyle--}
```
public final Byte getPenStyle()
```


Ottiene o imposta lo stile della penna del componente

**Returns:**
java.lang.Byte
### setPenStyle(Byte value) {#setPenStyle-java.lang.Byte-}
```
public final void setPenStyle(Byte value)
```


Ottiene o imposta lo stile della penna del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### getPenWidth() {#getPenWidth--}
```
public final Byte getPenWidth()
```


Ottiene o imposta la larghezza della penna del componente

**Returns:**
java.lang.Byte
### setPenWidth(Byte value) {#setPenWidth-java.lang.Byte-}
```
public final void setPenWidth(Byte value)
```


Ottiene o imposta la larghezza della penna del componente

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.Byte |  |

### equals(DropdownComponent other) {#equals-com.groupdocs.annotation.models.formatspecificcomponents.pdf.DropdownComponent-}
```
public final boolean equals(DropdownComponent other)
```


Confronta il componente Dropdown utilizzando il metodo Equals di IEquatable

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | [DropdownComponent](../../com.groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent) | L'oggetto DropdownComponent da confrontare con l'oggetto corrente |

**Returns:**
boolean -
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


Confronta i componenti Dropdown utilizzando il metodo Equals standard dell'oggetto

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


Restituisce l'hash code del componente Dropdown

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
