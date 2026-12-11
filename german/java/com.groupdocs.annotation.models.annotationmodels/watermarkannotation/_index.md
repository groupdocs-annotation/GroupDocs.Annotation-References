---
title: "WatermarkAnnotation"
second_title: "GroupDocs.Annotation für Java API-Referenz"
description: "Stellt Eigenschaften der Wasserzeichenannotation dar"
type: docs
weight: 28
url: /de/java/com.groupdocs.annotation.models.annotationmodels/watermarkannotation/
---
**Inheritance:**
java.lang.Object, [com.groupdocs.annotation.models.annotationmodels.AnnotationBase](../../com.groupdocs.annotation.models.annotationmodels/annotationbase)

**All Implemented Interfaces:**
[com.groupdocs.annotation.models.annotationmodels.interfaces.annotations.IWatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels.interfaces.annotations/iwatermarkannotation)
```
public class WatermarkAnnotation extends AnnotationBase implements IWatermarkAnnotation
```

Stellt Eigenschaften der Wasserzeichenannotation dar
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [WatermarkAnnotation()](#WatermarkAnnotation--) | Initialisiert eine neue Instanz der Klasse [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation). |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [getBox()](#getBox--) | Liest oder setzt die Position der Anmerkung |
| [setBox(Rectangle value)](#setBox-com.groupdocs.annotation.models.Rectangle-) | Liest oder setzt die Position der Anmerkung |
| [getAutoScale()](#getAutoScale--) | Liest oder legt die automatische Skalierung für das Wasserzeichen fest |
| [setAutoScale(Boolean value)](#setAutoScale-java.lang.Boolean-) | Liest oder legt die automatische Skalierung für das Wasserzeichen fest |
| [getText()](#getText--) | Liest oder legt den Wasserzeichen-Text fest |
| [setText(String value)](#setText-java.lang.String-) | Liest oder legt den Wasserzeichen-Text fest |
| [getFontColor()](#getFontColor--) | Liest oder legt die Schriftfarbe des Wasserzeichen-Texts fest |
| [setFontColor(Integer value)](#setFontColor-java.lang.Integer-) | Liest oder legt die Schriftfarbe des Wasserzeichen-Texts fest |
| [getFontFamily()](#getFontFamily--) | Liest oder legt die Schriftfamilie des Wasserzeichen-Texts fest |
| [setFontFamily(String value)](#setFontFamily-java.lang.String-) | Liest oder legt die Schriftfamilie des Wasserzeichen-Texts fest |
| [getFontSize()](#getFontSize--) | Liest oder legt die Schriftgröße des Wasserzeichen-Texts fest |
| [setFontSize(Double value)](#setFontSize-java.lang.Double-) | Liest oder legt die Schriftgröße des Wasserzeichen-Texts fest |
| [getOpacity()](#getOpacity--) | Liest oder setzt die Deckkraft der Anmerkung |
| [setOpacity(Double value)](#setOpacity-java.lang.Double-) | Liest oder setzt die Deckkraft der Anmerkung |
| [getAngle()](#getAngle--) | Liest oder legt den Rotationswinkel des Wasserzeichens fest |
| [setAngle(Double value)](#setAngle-java.lang.Double-) | Liest oder legt den Rotationswinkel des Wasserzeichens fest |
| [equals(WatermarkAnnotation other)](#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-) | Vergleicht Watermark Annotations mit der IEquatable Equals-Methode |
| [equals(Object o)](#equals-java.lang.Object-) | Vergleicht Watermark Annotations mit der standardmäßigen Objekt-Equals-Methode |
| [hashCode()](#hashCode--) | Gibt den HashCode der Watermark Annotation zurück |
| [deepClone()](#deepClone--) | Gibt eine neue Instanz mit denselben Werten zurück |
| [getHorizontalAlignment()](#getHorizontalAlignment--) | Liest oder legt die horizontale Ausrichtung des Wasserzeichens im Dokument fest |
| [setHorizontalAlignment(Integer value)](#setHorizontalAlignment-java.lang.Integer-) | Liest oder legt die horizontale Ausrichtung des Wasserzeichens im Dokument fest |
| [getVerticalAlignment()](#getVerticalAlignment--) | Liest oder legt die vertikale Ausrichtung des Wasserzeichens im Dokument fest |
| [setVerticalAlignment(Integer value)](#setVerticalAlignment-java.lang.Integer-) | Liest oder legt die vertikale Ausrichtung des Wasserzeichens im Dokument fest |
| [toString()](#toString--) |  |
| [toString(ToStringStyle toStringStyle)](#toString-org.apache.commons.lang3.builder.ToStringStyle-) |  |
### WatermarkAnnotation() {#WatermarkAnnotation--}
```
public WatermarkAnnotation()
```


Initialisiert eine neue Instanz der Klasse [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation).

### getBox() {#getBox--}
```
public final Rectangle getBox()
```


Liest oder setzt die Position der Anmerkung

**Returns:**
[Rectangle](../../com.groupdocs.annotation.models/rectangle)
### setBox(Rectangle value) {#setBox-com.groupdocs.annotation.models.Rectangle-}
```
public final void setBox(Rectangle value)
```


Liest oder setzt die Position der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [Rectangle](../../com.groupdocs.annotation.models/rectangle) |  |

### getAutoScale() {#getAutoScale--}
```
public final Boolean getAutoScale()
```


Liest oder legt die automatische Skalierung für das Wasserzeichen fest

**Returns:**
java.lang.Boolean -
### setAutoScale(Boolean value) {#setAutoScale-java.lang.Boolean-}
```
public final void setAutoScale(Boolean value)
```


Liest oder legt die automatische Skalierung für das Wasserzeichen fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Boolean |  |

### getText() {#getText--}
```
public final String getText()
```


Liest oder legt den Wasserzeichen-Text fest

**Returns:**
java.lang.String -
### setText(String value) {#setText-java.lang.String-}
```
public final void setText(String value)
```


Liest oder legt den Wasserzeichen-Text fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getFontColor() {#getFontColor--}
```
public final Integer getFontColor()
```


Liest oder legt die Schriftfarbe des Wasserzeichen-Texts fest

**Returns:**
java.lang.Integer -
### setFontColor(Integer value) {#setFontColor-java.lang.Integer-}
```
public final void setFontColor(Integer value)
```


Liest oder legt die Schriftfarbe des Wasserzeichen-Texts fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getFontFamily() {#getFontFamily--}
```
public final String getFontFamily()
```


Liest oder legt die Schriftfamilie des Wasserzeichen-Texts fest

**Returns:**
java.lang.String -
### setFontFamily(String value) {#setFontFamily-java.lang.String-}
```
public final void setFontFamily(String value)
```


Liest oder legt die Schriftfamilie des Wasserzeichen-Texts fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### getFontSize() {#getFontSize--}
```
public final Double getFontSize()
```


Liest oder legt die Schriftgröße des Wasserzeichen-Texts fest

**Returns:**
java.lang.Double -
### setFontSize(Double value) {#setFontSize-java.lang.Double-}
```
public final void setFontSize(Double value)
```


Liest oder legt die Schriftgröße des Wasserzeichen-Texts fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Double |  |

### getOpacity() {#getOpacity--}
```
public final Double getOpacity()
```


Liest oder setzt die Deckkraft der Anmerkung

**Returns:**
java.lang.Double -
### setOpacity(Double value) {#setOpacity-java.lang.Double-}
```
public final void setOpacity(Double value)
```


Liest oder setzt die Deckkraft der Anmerkung

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Double |  |

### getAngle() {#getAngle--}
```
public final Double getAngle()
```


Liest oder legt den Rotationswinkel des Wasserzeichens fest

**Returns:**
java.lang.Double -
### setAngle(Double value) {#setAngle-java.lang.Double-}
```
public final void setAngle(Double value)
```


Liest oder legt den Rotationswinkel des Wasserzeichens fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Double |  |

### equals(WatermarkAnnotation other) {#equals-com.groupdocs.annotation.models.annotationmodels.WatermarkAnnotation-}
```
public final boolean equals(WatermarkAnnotation other)
```


Vergleicht Watermark Annotations mit der IEquatable Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | [WatermarkAnnotation](../../com.groupdocs.annotation.models.annotationmodels/watermarkannotation) | Das WatermarkAnnotation-Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean -
### equals(Object o) {#equals-java.lang.Object-}
```
public boolean equals(Object o)
```


Vergleicht Watermark Annotations mit der standardmäßigen Objekt-Equals-Methode

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | java.lang.Object | Das Objekt zum Vergleich mit dem aktuellen Objekt |

**Returns:**
boolean
### hashCode() {#hashCode--}
```
public int hashCode()
```


Gibt den HashCode der Watermark Annotation zurück

**Returns:**
int
### deepClone() {#deepClone--}
```
public Object deepClone()
```


Gibt eine neue Instanz mit denselben Werten zurück

**Returns:**
java.lang.Object -
### getHorizontalAlignment() {#getHorizontalAlignment--}
```
public final Integer getHorizontalAlignment()
```


Liest oder legt die horizontale Ausrichtung des Wasserzeichens im Dokument fest

**Returns:**
java.lang.Integer -
### setHorizontalAlignment(Integer value) {#setHorizontalAlignment-java.lang.Integer-}
```
public final void setHorizontalAlignment(Integer value)
```


Liest oder legt die horizontale Ausrichtung des Wasserzeichens im Dokument fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

### getVerticalAlignment() {#getVerticalAlignment--}
```
public final Integer getVerticalAlignment()
```


Liest oder legt die vertikale Ausrichtung des Wasserzeichens im Dokument fest

**Returns:**
java.lang.Integer -
### setVerticalAlignment(Integer value) {#setVerticalAlignment-java.lang.Integer-}
```
public final void setVerticalAlignment(Integer value)
```


Liest oder legt die vertikale Ausrichtung des Wasserzeichens im Dokument fest

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.Integer |  |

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
