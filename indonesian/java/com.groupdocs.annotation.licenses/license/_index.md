---
title: "License"
second_title: "Referensi API GroupDocs.Annotation untuk Java"
description: "Menyediakan metode untuk melisensikan komponen."
type: docs
weight: 10
url: /id/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Menyediakan metode untuk melisensikan komponen. Pelajari lebih lanjut tentang pelisensian di sini.

--------------------

 **Learn more** 

 *  
 *  
## Constructors

| Constructor | Deskripsi |
| --- | --- |
| [License()](#License--) |  |
## Methods

| Method | Deskripsi |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Mendapatkan nilai yang menunjukkan apakah instance ini memiliki lisensi yang valid. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Melisensikan komponen. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Melisensikan komponen. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Melisensikan komponen. |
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


Mendapatkan nilai yang menunjukkan apakah instance ini memiliki lisensi yang valid.

Nilai:  true  jika instance ini memiliki lisensi yang valid; jika tidak,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Melisensikan komponen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| licenseStream | java.io.InputStream | Aliran lisensi. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Parameter | Type | Deskripsi |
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


Melisensikan komponen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| licensePath | java.nio.file.Path | Jalur lisensi. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Melisensikan komponen.

**Parameters:**
| Parameter | Type | Deskripsi |
| --- | --- | --- |
| licensePath | java.lang.String | Jalur lisensi. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




