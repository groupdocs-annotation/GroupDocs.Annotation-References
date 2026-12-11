---
title: "Licentie"
second_title: "GroupDocs.Annotation voor Java API-referentie"
description: "Biedt methoden om het component te licentiëren."
type: docs
weight: 10
url: /nl/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Biedt methoden om het component te licentiëren. Lees meer over licenties hier .

--------------------

 **Learn more** 

 *  
 *  
## Constructors

| Constructor | Beschrijving |
| --- | --- |
| [License()](#License--) |  |
## Methoden

| Methode | Beschrijving |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Haalt een waarde op die aangeeft of dit exemplaar een geldige licentie is. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Licentieert het component. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Licentieert het component. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Licentieert het component. |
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


Haalt een waarde op die aangeeft of dit exemplaar een geldige licentie is.

Waarde:  true  als deze instantie een geldige licentie is; anders,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Licentieert het component.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| licenseStream | java.io.InputStream | De licentiestroom. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Parameter | Type | Beschrijving |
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


Licentieert het component.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| licensePath | java.nio.file.Path | Het licentiepad. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Licentieert het component.

**Parameters:**
| Parameter | Type | Beschrijving |
| --- | --- | --- |
| licensePath | java.lang.String | Het licentiepad. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




