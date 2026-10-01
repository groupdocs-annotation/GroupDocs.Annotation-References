---
title: "许可证"
second_title: "GroupDocs.Annotation 适用于 Java API 参考"
description: "提供对组件进行授权的方法。"
type: docs
weight: 10
url: /zh/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

提供对组件进行授权的方法。了解更多关于授权的信息，请参阅 here 。

--------------------

 **Learn more** 

 *  
 *  
## 构造函数

| 构造函数 | 描述 |
| --- | --- |
| [License()](#License--) |  |
## 方法

| 方法 | 描述 |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | 获取一个值，指示此实例是否为有效许可证。 |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | 为组件授权。 |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | 为组件授权。 |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | 为组件授权。 |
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


获取一个值，指示此实例是否为有效许可证。

值：如果此实例是有效许可证，则为 true；否则为 false。

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


为组件授权。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| licenseStream | java.io.InputStream | 许可证流。 |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| 参数 | 类型 | 描述 |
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


为组件授权。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| licensePath | java.nio.file.Path | 许可证路径。 |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


为组件授权。

**Parameters:**
| 参数 | 类型 | 描述 |
| --- | --- | --- |
| licensePath | java.lang.String | 许可证路径。 |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




