---
title: "क्लास ReplacementAnnotation"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Models.AnnotationModels.ReplacementAnnotation क्लास। प्रतिस्थापन एनोटेशन गुणों का प्रतिनिधित्व करता है"
type: docs
weight: 680
url: /hi/net/groupdocs.annotation.models.annotationmodels/replacementannotation/
---
## ReplacementAnnotation class

प्रतिस्थापन एनोटेशन गुणों का प्रतिनिधित्व करता है

```csharp
public class ReplacementAnnotation : AnnotationBase, IEquatable<ReplacementAnnotation>, 
    IReplacementAnnotation
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [ReplacementAnnotation](replacementannotation/)() | `ReplacementAnnotation` क्लास का नया उदाहरण प्रारंभ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [BackgroundColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/backgroundcolor/) { get; set; } | प्रतिस्थापन एनोटेशन की पृष्ठभूमि रंग को प्राप्त करता है या सेट करता है |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [FontColor](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontcolor/) { get; set; } | प्रतिस्थापन एनोटेशन के पाठ रंग को प्राप्त करता है या सेट करता है |
| [FontSize](../../groupdocs.annotation.models.annotationmodels/replacementannotation/fontsize/) { get; set; } | प्रतिस्थापन एनोटेशन के पाठ आकार को प्राप्त करता है या सेट करता है |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | एनोटेशन का यूनिक आइडेंटिफायर प्राप्त करता है या सेट करता है। यह फ़ील्ड ऑटो-इन्क्रिमेंटेड है। |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [Opacity](../../groupdocs.annotation.models.annotationmodels/replacementannotation/opacity/) { get; set; } | प्रतिस्थापन एनोटेशन की अपारदर्शिता प्राप्त करता है या सेट करता है |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | पृष्ठ संख्या जहाँ एनोटेशन स्थित होना चाहिए |
| [Points](../../groupdocs.annotation.models.annotationmodels/replacementannotation/points/) { get; set; } | टेक्स्ट वाले आयतों का वर्णन करने वाले पॉइंट्स के संग्रह को प्राप्त करता है या सेट करता है |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | एनोटेशन से जुड़ी प्रतिक्रियाओं (टिप्पणियों) की सूची |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | पाठ की पूर्व स्थिति को संग्रहीत करता है। एनोटेट करने से पहले की स्थिति |
| [TextToReplace](../../groupdocs.annotation.models.annotationmodels/replacementannotation/texttoreplace/) { get; set; } | प्रतिस्थापित किए जाने वाले पाठ को प्राप्त करता है या सेट करता है |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | एनोटेशन लेखक को प्राप्त करता है या सेट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.annotationmodels/replacementannotation/clone/)() | एक ही मानों के साथ नया इंस्टेंस लौटाता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| override [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_2)(object) | मानक ऑब्जेक्ट Equals मेथड का उपयोग करके प्रतिस्थापन एनोटेशन की तुलना करता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/replacementannotation/equals/#equals_1)(ReplacementAnnotation) | IEquatable Equals मेथड का उपयोग करके प्रतिस्थापन एनोटेशन की तुलना करता है |
| override [GetHashCode](../../groupdocs.annotation.models.annotationmodels/replacementannotation/gethashcode/)() | प्रतिस्थापन एनोटेशन का HashCode लौटाता है |

## टिप्पणियाँ

**Learn more**

* More about annotation types and annotating PDF and Microsoft Word documents, Excel spreadsheets and PowerPoint Presentations: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding replacement annotations to documents of various types: [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)

### संबंधित देखें

* class [AnnotationBase](../annotationbase/)
* interface [IReplacementAnnotation](../../groupdocs.annotation.models.annotationmodels.interfaces.annotations/ireplacementannotation/)
* namespace [GroupDocs.Annotation.Models.AnnotationModels](../../groupdocs.annotation.models.annotationmodels/)
* assembly [GroupDocs.Annotation](../../)


