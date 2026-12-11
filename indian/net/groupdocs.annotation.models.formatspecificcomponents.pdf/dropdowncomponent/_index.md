---
title: "क्लास DropdownComponent"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf.DropdownComponent क्लास। ड्रॉपडाउन कॉम्पोनेन्ट की प्रॉपर्टीज़ का प्रतिनिधित्व करता है"
type: docs
weight: 820
url: /hi/net/groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/
---
## DropdownComponent class

ड्रॉपडाउन कंपोनेंट प्रॉपर्टीज़ का प्रतिनिधित्व करता है

```csharp
public class DropdownComponent : AnnotationBase, IDropdownComponent
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [DropdownComponent](dropdowncomponent/)() | `DropdownComponent` क्लास का नया इंस्टेंस इनिशियलाइज़ करता है। |

## गुण

| नाम | विवरण |
| --- | --- |
| [Box](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/box/) { get; set; } | घटक की स्थिति प्राप्त करता है या सेट करता है |
| [CreatedOn](../../groupdocs.annotation.models.annotationmodels/annotationbase/createdon/) { get; set; } | एनोटेशन निर्माण तिथि को प्राप्त करता है या सेट करता है |
| [Id](../../groupdocs.annotation.models.annotationmodels/annotationbase/id/) { get; set; } | एनोटेशन का यूनिक आइडेंटिफायर प्राप्त करता है या सेट करता है। यह फ़ील्ड ऑटो-इन्क्रिमेंटेड है। |
| [Message](../../groupdocs.annotation.models.annotationmodels/annotationbase/message/) { get; set; } | एनोटेशन संदेश को प्राप्त करता है या सेट करता है |
| [Options](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/options/) { get; set; } | विकल्पों (ड्रॉपडाउन आइटम) की सूची जो घटक पर क्लिक करने पर दिखाई जाएगी |
| [PageNumber](../../groupdocs.annotation.models.annotationmodels/annotationbase/pagenumber/) { get; set; } | पृष्ठ संख्या जहाँ एनोटेशन स्थित होना चाहिए |
| [PenColor](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/pencolor/) { get; set; } | घटक की पेन का रंग प्राप्त करता है या सेट करता है |
| [PenStyle](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/penstyle/) { get; set; } | घटक की पेन शैली प्राप्त करता है या सेट करता है |
| [PenWidth](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/penwidth/) { get; set; } | घटक की पेन चौड़ाई प्राप्त करता है या सेट करता है |
| [Placeholder](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/placeholder/) { get; set; } | पाठ जो तब दिखाया जाता है जब अभी तक कोई विकल्प चयनित नहीं हुआ है |
| [Replies](../../groupdocs.annotation.models.annotationmodels/annotationbase/replies/) { get; set; } | एनोटेशन से जुड़ी प्रतिक्रियाओं (टिप्पणियों) की सूची |
| [SelectedOption](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/selectedoption/) { get; set; } | डिफ़ॉल्ट रूप से चयनित होने वाला विकल्प संख्या |
| [StateBeforeAnnotation](../../groupdocs.annotation.models.annotationmodels/annotationbase/statebeforeannotation/) { get; set; } | पाठ की पूर्व स्थिति को संग्रहीत करता है। एनोटेट करने से पहले की स्थिति |
| [Type](../../groupdocs.annotation.models.annotationmodels/annotationbase/type/) { get; set; } | एनोटेशन प्रकार को प्राप्त करता है या सेट करता है |
| [User](../../groupdocs.annotation.models.annotationmodels/annotationbase/user/) { get; set; } | एनोटेशन लेखक को प्राप्त करता है या सेट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| override [Clone](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/clone/)() | एक ही मानों के साथ नया इंस्टेंस लौटाता है |
| [Equals](../../groupdocs.annotation.models.annotationmodels/annotationbase/equals/)(AnnotationBase) | IEquatable Equals मेथड का उपयोग करके बेस एनोटेशन्स की तुलना करता है |
| [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/equals/#equals_1)(DropdownComponent) | IEquatable Equals मेथड का उपयोग करके ड्रॉपडाउन कॉम्पोनेन्ट की तुलना करता है |
| override [Equals](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/equals/#equals_2)(object) | स्टैंडर्ड ऑब्जेक्ट Equals मेथड का उपयोग करके ड्रॉपडाउन कॉम्पोनेन्ट्स की तुलना करता है |
| override [GetHashCode](../../groupdocs.annotation.models.formatspecificcomponents.pdf/dropdowncomponent/gethashcode/)() | ड्रॉपडाउन कॉम्पोनेन्ट का हैशकोड लौटाता है |

## टिप्पणियाँ

**Learn more**

* More about annotation types and annotating PDF: [How to annotate documents using GroupDocs.Annotation for .NET](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* More about adding dropdown components to PDF: [How to add dropdown component in C#](https://docs.groupdocs.com/display/annotationnet/Add+dropdown+component)

### संबंधित देखें

* class [AnnotationBase](../../groupdocs.annotation.models.annotationmodels/annotationbase/)
* interface [IDropdownComponent](../../groupdocs.annotation.models.formatspecificcomponents.pdf.interfaces/idropdowncomponent/)
* namespace [GroupDocs.Annotation.Models.FormatSpecificComponents.Pdf](../../groupdocs.annotation.models.formatspecificcomponents.pdf/)
* assembly [GroupDocs.Annotation](../../)


