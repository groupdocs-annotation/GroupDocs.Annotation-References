---
title: "क्लास TextFieldAnnotation"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Models.AnnotationModels.TextFieldAnnotation क्लास। टेक्स्ट फ़ील्ड एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 730
url: /hi/net/groupdocs.annotation.models.annotationmodels/textfieldannotation/
---
## TextFieldAnnotation class

टेक्स्ट फ़ील्ड एनोटेशन गुणों का प्रतिनिधित्व करता है

```csharp
public class TextFieldAnnotation : AnnotationBase, IEquatable<TextFieldAnnotation>, 
    ITextFieldAnnotation
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [TextFieldAnnotation](textfieldannotation/)() | `TextFieldAnnotation` क्लास का नया इंस्टेंस इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/backgroundcolor/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन की बैकग्राउंड रंग प्राप्त करता है या सेट करता है |
| [Box](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/box/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन की स्थिति प्राप्त करता है या सेट करता है |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontcolor/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन के टेक्स्ट फ़ॉन्ट रंग को प्राप्त करता है या सेट करता है |
| [FontFamily](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontfamily/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन के टेक्स्ट फ़ॉन्ट फ़ैमिली को प्राप्त करता है या सेट करता है |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/fontsize/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन के फ़ॉन्ट आकार को प्राप्त करता है या सेट करता है |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | एनोटेशन का यूनिक आइडेंटिफायर प्राप्त करता है या सेट करता है। यह फ़ील्ड ऑटो-इन्क्रिमेंटेड है। |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/opacity/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन की अपारदर्शिता प्राप्त करता है या सेट करता है |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | पृष्ठ संख्या जहाँ एनोटेशन स्थित होना चाहिए |
| [PenColor](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/pencolor/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन के पेन रंग को प्राप्त करता है या सेट करता है |
| [PenStyle](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penstyle/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन के पेन शैली को प्राप्त करता है या सेट करता है |
| [PenWidth](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/penwidth/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन की पेन चौड़ाई प्राप्त करता है या सेट करता है |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | एनोटेशन से जुड़ी प्रतिक्रियाओं (टिप्पणियों) की सूची |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | पाठ की पूर्व स्थिति को संग्रहीत करता है। एनोटेट करने से पहले की स्थिति |
| [Text](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/text/) { get; set; } | टेक्स्ट फ़ील्ड एनोटेशन का टेक्स्ट प्राप्त करता है या सेट करता है |
| [TextHorizontalAlignment](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/texthorizontalalignment/) { get; set; } | टेक्स्ट की क्षैतिज संरेखण प्राप्त करता है या सेट करता है |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | एनोटेशन लेखक को प्राप्त करता है या सेट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/clone/)() | एक ही मानों के साथ नया इंस्टेंस लौटाता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_2)(object) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके टेक्स्ट फ़ील्ड एनोटेशन की तुलना करता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/equals/#equals_1)(TextFieldAnnotation) | IEquatable Equals मेथड का उपयोग करके टेक्स्ट फ़ील्ड एनोटेशन की तुलना करता है |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/textfieldannotation/gethashcode/)() | टेक्स्ट फ़ील्ड एनोटेशन का HashCode लौटाता है |

## टिप्पणियाँ

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding text field annotations to documents of various types: [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)

### संबंधित देखें

* class [AnnotationBase](../annotationbase/)
* interface [ITextFieldAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/itextfieldannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


