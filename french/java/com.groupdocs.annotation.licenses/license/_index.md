---
title: "License"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Fournit des méthodes pour licencier le composant."
type: docs
weight: 10
url: /fr/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Fournit des méthodes pour licencier le composant. En savoir plus sur la licence ici.

--------------------

 **Learn more** 

 *  
 *  
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [License()](#License--) |  |
## Méthodes

| Méthode | Description |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Obtient une valeur indiquant si cette instance est une licence valide. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Licence le composant. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Licence le composant. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Licence le composant. |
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


Obtient une valeur indiquant si cette instance est une licence valide.

Valeur:  vrai  si cette instance est une licence valide ; sinon,  faux .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Licence le composant.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| licenseStream | java.io.InputStream | Le flux de licence. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Paramètre | Type | Description |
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


Licence le composant.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| licensePath | java.nio.file.Path | Le chemin de la licence. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Licence le composant.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| licensePath | java.lang.String | Le chemin de la licence. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




