---
title: "लाइसेंस"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "घटक को लाइसेंस करने के लिए विधियाँ प्रदान करता है।"
type: docs
weight: 10
url: /hi/java/com.groupdocs.annotation.licenses/license/
---
**Inheritance:**
java.lang.Object
```
public class License
```

घटक को लाइसेंस करने के लिए मेथड्स प्रदान करता है। लाइसेंसिंग के बारे में अधिक जानने के लिए यहाँ देखें।

--------------------

 **Learn more** 

 *  
 *  
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [License()](#License--) |  |
## विधियाँ

| विधि | विवरण |
| --- | --- |
| [isValidMeteredLicense()](#isValidMeteredLicense--) |  |
| [isValidLicense()](#isValidLicense--) | यह दर्शाने वाला मान प्राप्त करता है कि यह इंस्टेंस वैध लाइसेंस है या नहीं। |
| [setLicense(InputStream licenseStream)](#setLicense-java.io.InputStream-) | घटक को लाइसेंस करता है। |
| [setLicenseInternal(System.IO.Stream licenseStream)](#setLicenseInternal-com.aspose.ms.System.IO.Stream-) |  |
| [setMeteredLicense()](#setMeteredLicense--) |  |
| [setLicense(Path licensePath)](#setLicense-java.nio.file.Path-) | घटक को लाइसेंस करता है। |
| [setLicense(String licensePath)](#setLicense-java.lang.String-) | घटक को लाइसेंस करता है। |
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


यह दर्शाने वाला मान प्राप्त करता है कि यह इंस्टेंस वैध लाइसेंस है या नहीं।

मान:  true  यदि यह उदाहरण वैध लाइसेंस है; अन्यथा,  false .

**Returns:**
boolean
### setLicense(InputStream licenseStream) {#setLicense-java.io.InputStream-}
```
public final void setLicense(InputStream licenseStream)
```


घटक को लाइसेंस करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| licenseStream | java.io.InputStream | लाइसेंस स्ट्रीम। |

### setLicenseInternal(System.IO.Stream licenseStream) {#setLicenseInternal-com.aspose.ms.System.IO.Stream-}
```
public void setLicenseInternal(System.IO.Stream licenseStream)
```




**Parameters:**
| पैरामीटर | प्रकार | विवरण |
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


घटक को लाइसेंस करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| licensePath | java.nio.file.Path | लाइसेंस पथ। |

### setLicense(String licensePath) {#setLicense-java.lang.String-}
```
public final void setLicense(String licensePath)
```


घटक को लाइसेंस करता है।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| licensePath | java.lang.String | लाइसेंस पथ। |

### resetLicense() {#resetLicense--}
```
public static void resetLicense()
```




