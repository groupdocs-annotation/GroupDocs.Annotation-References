---
title: "Metered"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يوفر طرقًا لتطبيق ترخيص Metered."
type: docs
weight: 11
url: /ar/java/com.groupdocs.annotation.licenses/metered/
---
**Inheritance:**
java.lang.Object
```
public class Metered
```

يوفر أساليب لتطبيق ترخيص  Metered  .

--------------------

 **Learn more** 

 *  
 *  
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [Metered()](#Metered--) | يُنشئ نسخة جديدة من هذه الفئة. |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [setMeteredKey(String publicKey, String privateKey)](#setMeteredKey-java.lang.String-java.lang.String-) | يفعل المنتج باستخدام مفاتيح Metered. |
| [getConsumptionQuantity()](#getConsumptionQuantity--) | يسترجع مقدار الـ MBs المعالجة. |
| [getConsumptionCredit()](#getConsumptionCredit--) | يسترجع عدد الأرصدة المستهلكة. |
| [increaseBytesCount(double length)](#increaseBytesCount-double-) |  |
| [increaseCreditsByBytesCount(double length)](#increaseCreditsByBytesCount-double-) |  |
| [increaseCreditsByOne()](#increaseCreditsByOne--) |  |
### Metered() {#Metered--}
```
public Metered()
```


يُنشئ نسخة جديدة من هذه الفئة.

### setMeteredKey(String publicKey, String privateKey) {#setMeteredKey-java.lang.String-java.lang.String-}
```
public final void setMeteredKey(String publicKey, String privateKey)
```


يفعل المنتج باستخدام مفاتيح Metered.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| publicKey | java.lang.String | المفتاح العام |
| privateKey | java.lang.String | المفتاح الخاص |

### getConsumptionQuantity() {#getConsumptionQuantity--}
```
public static double getConsumptionQuantity()
```


يسترجع مقدار الـ MBs المعالجة.

**Returns:**
double - كمية الاستهلاك
### getConsumptionCredit() {#getConsumptionCredit--}
```
public static double getConsumptionCredit()
```


يسترجع عدد الأرصدة المستهلكة.

**Returns:**
double - رصيد الاستهلاك
### increaseBytesCount(double length) {#increaseBytesCount-double-}
```
public static void increaseBytesCount(double length)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الطول | double |  |

### increaseCreditsByBytesCount(double length) {#increaseCreditsByBytesCount-double-}
```
public static void increaseCreditsByBytesCount(double length)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| الطول | double |  |

### increaseCreditsByOne() {#increaseCreditsByOne--}
```
public static void increaseCreditsByOne()
```




