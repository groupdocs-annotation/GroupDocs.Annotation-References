---
title: "Licencia"
second_title: "Referencia de la API de GroupDocs.Annotation para Java"
description: "Proporciona métodos para aplicar la licencia Metered."
type: docs
weight: 10
url: /es/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Proporciona métodos para licenciar el componente. Obtenga más información sobre la licencia aquí.

--------------------

 **Learn more** 

 *  
 *  
## Constructores

| Constructor | Descripción |
| --- | --- |
| [License()](#License--) |  |
## Métodos

| Método | Descripción |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Obtiene un valor que indica si esta instancia tiene una licencia válida. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Licencia el componente. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Licencia el componente. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Licencia el componente. |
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


Obtiene un valor que indica si esta instancia tiene una licencia válida.

Valor:  true  si esta instancia es una licencia válida; de lo contrario,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Licencia el componente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| licenseStream | java.io.InputStream | El flujo de licencia. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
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


Licencia el componente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| licensePath | java.nio.file.Path | La ruta de la licencia. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Licencia el componente.

**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| licensePath | java.lang.String | La ruta de la licencia. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




