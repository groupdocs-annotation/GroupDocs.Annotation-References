---
title: "License"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Fornisce metodi per licenziare il componente."
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Fornisce metodi per licenziare il componente. Scopri di più sulla licenza qui.

--------------------

 **Learn more** 

 *  
 *  
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [License()](#License--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Ottiene un valore che indica se questa istanza è una licenza valida. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Licenzia il componente. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Licenzia il componente. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Licenzia il componente. |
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


Ottiene un valore che indica se questa istanza è una licenza valida.

Valore:  true  se questa istanza è una licenza valida; altrimenti,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Licenzia il componente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| licenseStream | java.io.InputStream | Il flusso di licenza. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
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


Licenzia il componente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| licensePath | java.nio.file.Path | Il percorso della licenza. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Licenzia il componente.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| licensePath | java.lang.String | Il percorso della licenza. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




