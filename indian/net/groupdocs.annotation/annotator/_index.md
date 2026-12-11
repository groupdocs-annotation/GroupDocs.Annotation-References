---
title: "क्लास Annotator"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Annotator class. Annotator क्लास GroupDocs.Annotation API का केंद्रीय घटक है, जिसे विभिन्न फ़ॉर्मेट्स में दस्तावेज़ एनोटेशन प्रक्रिया को प्रबंधित और सुगम बनाने के लिए डिज़ाइन किया गया है। यह विविध एनोटेशन प्रकारों को लागू करने के लिए एक सहज इंटरफ़ेस प्रदान करता है, जिससे यह एनोटेशन कार्यक्षमता को एकीकृत करने का प्रमुख उपकरण बनता है"
type: docs
weight: 10
url: /hi/net/groupdocs.annotation/annotator/
---
## Annotator class

'Annotator' क्लास GroupDocs.Annotation API का केंद्रीय घटक है, जिसे विभिन्न फ़ॉर्मेट्स में दस्तावेज़ टिप्पणी प्रक्रिया को प्रबंधित और सुगम बनाने के लिए डिज़ाइन किया गया है। यह विविध टिप्पणी प्रकारों को लागू करने के लिए एक सहज इंटरफ़ेस प्रदान करता है, जिससे यह टिप्पणी कार्यक्षमता को एकीकृत करने का मुख्य उपकरण बन जाता है।

```csharp
public class Annotator : IDisposable
```

## कंस्ट्रक्टर्स

| नाम | विवरण |
| --- | --- |
| [Annotator](annotator/#constructor)(Stream) | डॉक्यूमेंट स्ट्रीम को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_4)(string) | डॉक्यूमेंट पाथ को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_1)(Stream, AnnotatorSettings) | डॉक्यूमेंट स्ट्रीम और सेटिंग्स को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_2)(Stream, LoadOptions) | डॉक्यूमेंट स्ट्रीम और विकल्पों को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_5)(string, AnnotatorSettings) | डॉक्यूमेंट पाथ और सेटिंग्स को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_6)(string, LoadOptions) | डॉक्यूमेंट पाथ और विकल्पों को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_3)(Stream, LoadOptions, AnnotatorSettings) | डॉक्यूमेंट स्ट्रीम, विकल्प और सेटिंग्स को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |
| [Annotator](annotator/#constructor_7)(string, LoadOptions, AnnotatorSettings) | डॉक्यूमेंट पाथ, विकल्प और सेटिंग्स को स्वीकार करने वाले annotator क्लास को इनिशियलाइज़ करें |

## गुण

| नाम | विवरण |
| --- | --- |
| [Document](../../groupdocs.annotation/annotator/document/) { get; } | अपलोड किए गए दस्तावेज़ के बारे में विभिन्न जानकारी शामिल है |
| [ProcessPages](../../groupdocs.annotation/annotator/processpages/) { get; set; } | प्रसंस्कृत पृष्ठों की गिनती |
| [Rotation](../../groupdocs.annotation/annotator/rotation/) { get; set; } | दस्तावेज़ के घूर्णन कोण को निर्दिष्ट करता है |

## मेथड्स

| नाम | विवरण |
| --- | --- |
| [Add](../../groupdocs.annotation/annotator/add/#add)(AnnotationBase) | दस्तावेज़ में टिप्पणी जोड़ता है |
| [Add](../../groupdocs.annotation/annotator/add/#add_1)(List&lt;AnnotationBase&gt;) | दस्तावेज़ में टिप्पणियों का संग्रह जोड़ता है। |
| [Dispose](../../groupdocs.annotation/annotator/dispose/)() | निपटान करें |
| [ExportAnnotationsFromXMLFile](../../groupdocs.annotation/annotator/exportannotationsfromxmlfile/)(string) | XML फ़ाइल से टिप्पणियों को निर्यात करें। |
| [Get](../../groupdocs.annotation/annotator/get/#get)() | दस्तावेज़ टिप्पणियों के संग्रह प्राप्त करता है। |
| [Get](../../groupdocs.annotation/annotator/get/#get_1)(AnnotationType) | टिप्पणी प्रकार के आधार पर दस्तावेज़ टिप्पणियों का संग्रह प्राप्त करता है। |
| [GetVersion](../../groupdocs.annotation/annotator/getversion/)(object) | संस्करणों से टिप्पणियां प्राप्त करें। |
| [GetVersionsList](../../groupdocs.annotation/annotator/getversionslist/)() | संस्करण प्राप्त करें। |
| [ImportAnnotationsFromDocument](../../groupdocs.annotation/annotator/importannotationsfromdocument/)(string) | दस्तावेज़ से XML फ़ाइल में टिप्पणियों को आयात करें। |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove)(AnnotationBase) | दस्तावेज़ से टिप्पणी हटाता है। |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_1)(int) | आईडी द्वारा टिप्पणी सूची से टिप्पणी हटाता है। |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_2)(List&lt;AnnotationBase&gt;) | दस्तावेज़ से टिप्पणियों का संग्रह हटाता है। |
| [Remove](../../groupdocs.annotation/annotator/remove/#remove_3)(List&lt;int&gt;) | प्रदान किए गए टिप्पणी आईडी द्वारा दस्तावेज़ से टिप्पणियों का संग्रह हटाता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save)() | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save_1)(SaveOptions) | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save_2)(Stream) | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save_4)(string) | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save_3)(Stream, SaveOptions) | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Save](../../groupdocs.annotation/annotator/save/#save_5)(string, SaveOptions) | टिप्पणियों को जोड़ने, अपडेट करने या हटाने के बाद दस्तावेज़ को सहेजता है। |
| [Update](../../groupdocs.annotation/annotator/update/#update)(AnnotationBase) | आईडी द्वारा दस्तावेज़ टिप्पणी को अपडेट करता है। |
| [Update](../../groupdocs.annotation/annotator/update/#update_1)(List&lt;AnnotationBase&gt;) | पहले की सूची को नई सूची से प्रतिस्थापित करके दस्तावेज़ टिप्पणियों के संग्रह को अपडेट करता है |

## टिप्पणियाँ

**Learn more**

* More about GroupDocs.Annotation features: [GroupDocs.Annotation Developer Guide](https://docs.groupdocs.com/display/annotationnet/Developer+Guide)

### संबंधित देखें

* namespace [GroupDocs.Annotation](../../groupdocs.annotation/)
* assembly [GroupDocs.Annotation](../../)


