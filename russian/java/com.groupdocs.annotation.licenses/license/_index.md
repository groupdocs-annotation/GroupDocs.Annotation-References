---
title: "Лицензия"
second_title: "Справочник API GroupDocs.Annotation для Java"
description: "Предоставляет методы для лицензирования компонента."
type: docs
weight: 10
url: /ru/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

Предоставляет методы лицензирования компонента. Узнайте больше о лицензировании здесь.

--------------------

 **Learn more** 

 *  
 *  
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [License()](#License--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | Получает значение, указывающее, является ли данный экземпляр действительной лицензией. |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | Лицензирует компонент. |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | Лицензирует компонент. |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | Лицензирует компонент. |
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


Получает значение, указывающее, является ли данный экземпляр действительной лицензией.

Значение:  true  если этот экземпляр имеет действительную лицензию; иначе,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


Лицензирует компонент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| licenseStream | java.io.InputStream | Поток лицензии. |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| Параметр | Тип | Описание |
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


Лицензирует компонент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| licensePath | java.nio.file.Path | Путь к лицензии. |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


Лицензирует компонент.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| licensePath | java.lang.String | Путь к лицензии. |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




