---
title: "क्लास EllipseAnnotation"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Models.AnnotationModels.EllipseAnnotation क्लास। एलिप्स एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 240
url: /hi/net/groupdocs.annotation.models.annotationmodels/ellipseannotation/
---
## EllipseAnnotation class

दीर्घवृत्त एनोटेशन गुण दर्शाता है।

```csharp
public class EllipseAnnotation : AnnotationBase, IEllipseAnnotation, IEquatable<EllipseAnnotation>
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [EllipseAnnotation](ellipseannotation/)() | `EllipseAnnotation` क्लास का नया इंस्टेंस इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/backgroundcolor/) { get; set; } | एलिप्स एनोटेशन की पृष्ठभूमि रंग प्राप्त करता है या सेट करता है |
| [Box](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/box/) { get; set; } | एलिप्स एनोटेशन की स्थिति प्राप्त करता है या सेट करता है |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | एनोटेशन का यूनिक आइडेंटिफायर प्राप्त करता है या सेट करता है। यह फ़ील्ड ऑटो-इन्क्रिमेंटेड है। |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/opacity/) { get; set; } | एनोटेशन अपारदर्शिता को प्राप्त करता है या सेट करता है |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | पृष्ठ संख्या जहाँ एनोटेशन स्थित होना चाहिए |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/pencolor/) { get; set; } | एलिप्स एनोटेशन के पेन रंग को प्राप्त करता है या सेट करता है |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penstyle/) { get; set; } | एलिप्स एनोटेशन के पेन शैली को प्राप्त करता है या सेट करता है |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/penwidth/) { get; set; } | एलिप्स एनोटेशन के पेन चौड़ाई को प्राप्त करता है या सेट करता है |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | एनोटेशन से जुड़ी प्रतिक्रियाओं (टिप्पणियों) की सूची |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | पाठ की पूर्व स्थिति को संग्रहीत करता है। एनोटेट करने से पहले की स्थिति |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | एनोटेशन लेखक को प्राप्त करता है या सेट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/clone/)() | एक ही मानों के साथ नया इंस्टेंस लौटाता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_1)(EllipseAnnotation) | IEquatable Equals मेथड का उपयोग करके एलिप्स एनोटेशन की तुलना करता है |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/equals/#equals_2)(object) | मानक ऑब्जेक्ट Equals मेथड का उपयोग करके एलिप्स एनोटेशन की तुलना करता है |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/ellipseannotation/gethashcode/)() | एलिप्स एनोटेशन का HashCode लौटाता है |

## टिप्पणियाँ

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding ellipse annotations to documents of various types: [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)

### संबंधित देखें

* class [AnnotationBase](../annotationbase/)
* interface [IEllipseAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/iellipseannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


