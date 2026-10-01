---
title: "क्लास AnnotationBase"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Models.AnnotationModels.AnnotationBase क्लास। सभी एनोटेशन प्रकारों के लिए बेस क्लास। बुनियादी एनोटेशन जानकारी शामिल करता है"
type: docs
weight: 200
url: /hi/net/groupdocs.annotation.models.annotationmodels/annotationbase/
---
## AnnotationBase class

सभी एनोटेशन प्रकारों के लिए बेस क्लास। बुनियादी एनोटेशन जानकारी शामिल है।

```csharp
public abstract class AnnotationBase : ICloneable, IEquatable<AnnotationBase>
```

## गुण

| नाम | विवरण |
| --- | --- |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | एनोटेशन का यूनिक आइडेंटिफायर प्राप्त करता है या सेट करता है। यह फ़ील्ड ऑटो-इन्क्रिमेंटेड है। |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | पृष्ठ संख्या जहाँ एनोटेशन स्थित होना चाहिए |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | एनोटेशन से जुड़ी प्रतिक्रियाओं (टिप्पणियों) की सूची |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | पाठ की पूर्व स्थिति को संग्रहीत करता है। एनोटेट करने से पहले की स्थिति |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | एनोटेशन लेखक को प्राप्त करता है या सेट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| virtual [Clone](../../groupdocs.annotation.models.annotationmodels/annotationbase/clone/)() | एक ही मानों के साथ नया इंस्टेंस लौटाता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals)(AnnotationBase) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/#equals_1)(object) | मानक ऑब्जेक्ट Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/annotationbase/gethashcode/)() | AnnotationBase के Message, PageNumber और Type प्रॉपर्टीज़ का HashCode लौटाता है |

### संबंधित देखें

* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


