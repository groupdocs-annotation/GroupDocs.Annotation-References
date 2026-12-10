---
title: "رخصة"
second_title: "مرجع API لـ GroupDocs.Annotation للـ Java"
description: "يوفر أساليب لترخيص المكوّن."
type: docs
weight: 10
url: /ar/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

يوفر طرقًا لترخيص المكوّن. تعرف على المزيد حول الترخيص هنا.

--------------------

 **Learn more** 

 *  
 *  
## المُنشئات

| المُنشئ | الوصف |
| --- | --- |
| [License()](#License--) |  |
## الطرق

| الطريقة | الوصف |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | يحصل على قيمة تشير إلى ما إذا كانت هذه النسخة رخصة صالحة. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | يرخص المكوّن. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | يرخص المكوّن. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | يرخص المكوّن. |
| [resetLicense()](#resetLicense--) |  |
### License() {#License--}
```
public License()
```


### isValidMeteredLicense() {#isValidMeteredLicense--}
```
public static boolean isValidMeteredLicense()
```




**Returns:**
boolean
### isValidLicense() {#isValidLicense--}
```
public static boolean isValidLicense()
```


يحصل على قيمة تشير إلى ما إذا كانت هذه النسخة رخصة صالحة.

القيمة:  true  إذا كان هذا الكائن يحمل ترخيصًا صالحًا؛ وإلا،  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


يرخص المكوّن.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| licenseStream | java.io.InputStream | دفق الترخيص. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| licenseStream | com.aspose.ms.System.IO.Stream |  |

### setMeteredLicense() {#setMeteredLicense--}
```
public final void setMeteredLicense()
```




### setLicense(Path licensePath) {#setLicense-java.nio.file.Path-}
```
public final void setLicense(Path licensePath)
```


يرخص المكوّن.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| licensePath | java.nio.file.Path | مسار الترخيص. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


يرخص المكوّن.

**Parameters:**
| معامل | نوع | الوصف |
| --- | --- | --- |
| licensePath | java.lang.String | مسار الترخيص. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




