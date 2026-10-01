---
title: "IOException"
second_title: "GroupDocs.Annotation for Java API Reference"
description: "फ़ाइल प्रोसेसिंग विफल होने पर फेंकी जाने वाली अपवाद"
type: docs
weight: 14
url: /hi/java/com.groupdocs.annotation.exceptions/ioexception/
---
**Inheritance:**
java.lang.Object, java.lang.Throwable, java.lang.Exception, java.lang.RuntimeException, com.aspose.ms.System.Exception, com.groupdocs.foundation.exception.GroupDocsException, [com.groupdocs.annotation.exceptions.AnnotatorException](../../com.groupdocs.annotation.exceptions/annotatorexception)
```
public class IOException extends AnnotatorException
```

फ़ाइल प्रोसेसिंग विफल होने पर फेंकी जाने वाली अपवाद
## निर्माता

| निर्माता | विवरण |
| --- | --- |
| [IOException(String message)](#IOException-java.lang.String-) | एक नया इंस्टेंस प्रारंभ करता है [IOException](../../com.groupdocs.annotation.exceptions/ioexception) क्लास का। |
| [IOException(String message, RuntimeException innerException)](#IOException-java.lang.String-java.lang.RuntimeException-) | एक नया इंस्टेंस प्रारंभ करता है [IOException](../../com.groupdocs.annotation.exceptions/ioexception) क्लास का। |
### IOException(String message) {#IOException-java.lang.String-}
```
public IOException(String message)
```


एक नया इंस्टेंस प्रारंभ करता है [IOException](../../com.groupdocs.annotation.exceptions/ioexception) क्लास का।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| संदेश | java.lang.String | त्रुटि का वर्णन करने वाला संदेश। |

### IOException(String message, RuntimeException innerException) {#IOException-java.lang.String-java.lang.RuntimeException-}
```
public IOException(String message, RuntimeException innerException)
```


एक नया इंस्टेंस प्रारंभ करता है [IOException](../../com.groupdocs.annotation.exceptions/ioexception) क्लास का।

**Parameters:**
| पैरामीटर | प्रकार | विवरण |
| --- | --- | --- |
| संदेश | java.lang.String | अपवाद का कारण समझाने वाला त्रुटि संदेश। |
| innerException | java.lang.RuntimeException | वर्तमान अपवाद का कारण बनने वाला अपवाद, या यदि कोई आंतरिक अपवाद निर्दिष्ट नहीं किया गया हो तो शून्य संदर्भ (विज़ुअल बेसिक में Nothing)। |

