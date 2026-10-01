---
title: "एनम AnnotationType"
second_title: "GroupDocs.Annotation .NET के लिए API रेफ़रेंस"
description: "GroupDocs.Annotation.Options.AnnotationType एनम। .NET के लिए GroupDocs.Annotation द्वारा समर्थित एनोटेशन प्रकारों का वर्णन करने वाली एनेमरेशन।"
type: docs
weight: 990
url: /hi/net/groupdocs.annotation.options/annotationtype/
---
## AnnotationType enumeration

एन्यूमरेशन जो .NET के लिए GroupDocs.Annotation द्वारा समर्थित एनोटेशन प्रकारों का वर्णन करता है।

```csharp
[Flags]
public enum AnnotationType
```

### वैल्यूज़

| नाम | वैल्यू | विवरण |
| --- | --- | --- |
| None | `0` | डिफ़ॉल्ट मान |
| Area | `2` | एरिया एनोटेशन प्रकार जो दस्तावेज़ पेज के भीतर आयताकार क्षेत्र को हाइलाइट करता है। |
| Arrow | `4` | एनोटेशन प्रकार जो दस्तावेज़ पेज पर तीर बनाता है। |
| Distance | `8` | एनोटेशन प्रकार जो दस्तावेज़ पेज के तत्वों के बीच दूरी को मापता है। |
| Ellipse | `10` | एलिप्टिक रूप का एनोटेशन जो दस्तावेज़ सामग्री के भागों को चिह्नित करता है। |
| Link | `20` | रिमोट संसाधन के लिए हाइपरलिंक का प्रतिनिधित्व करने वाला एनोटेशन प्रकार |
| Point | `40` | डॉक्यूमेंट पेज के किसी भी स्थान पर टिप्पणी चिपकाने वाला पॉइंट एनोटेशन प्रकार |
| Polyline | `80` | डॉक्यूमेंट पेज में ड्राइंग शैप्स और फ्रीहैंड लाइन्स जोड़ने की अनुमति देने वाला पॉलीलाइन एनोटेशन प्रकार |
| ResourcesRedaction | `100` | काली आयत के पीछे टेक्स्ट सामग्री को छिपाने वाला एनोटेशन प्रकार |
| TextField | `200` | रंगीन फ्रेम के भीतर टेक्स्टुअल टिप्पणी को दर्शाने वाला टेक्स्ट फ़ील्ड एनोटेशन प्रकार |
| TextHighlight | `400` | चयनित टेक्स्ट को हाईलाइट और टिप्पणी करने वाला एनोटेशन प्रकार |
| TextRedaction | `800` | चयनित टेक्स्ट के भाग को काली आयत से भरने वाला एनोटेशन प्रकार। |
| TextReplacement | `1000` | मूल टेक्स्ट को प्रदान किए गए अन्य टेक्स्ट फ्रैगमेंट से बदलने वाला एनोटेशन प्रकार |
| TextStrikeout | `2000` | टेक्स्ट फ्रैगमेंट को स्ट्राइकथ्रू स्टाइलिंग के साथ चिह्नित करने वाला एनोटेशन प्रकार |
| TextUnderline | `4000` | टेक्स्ट को अंडरलाइन स्टाइलिंग के साथ चिह्नित करने वाला एनोटेशन प्रकार |
| Watermark | `8000` | डॉक्यूमेंट पेज पर टेक्स्टुअल वॉटरमार्क जोड़ने वाला एनोटेशन प्रकार |
| Image | `10000` | डॉक्यूमेंट पेज सामग्री के ऊपर इमेज ओवरले जोड़ने वाला एनोटेशन प्रकार |
| Dropdown | `20000` | पीडीएफ डॉक्यूमेंट के लिए ड्रॉपडाउन कंपोनेंट जोड़ने वाला कंपोनेंट प्रकार **only** |
| Checkbox | `21000` | पीडीएफ डॉक्यूमेंट के लिए चेकबॉक्स जोड़ने वाला एनोटेशन प्रकार |
| Button | `22000` | पीडीएफ डॉक्यूमेंट के लिए बटन जोड़ने वाला एनोटेशन प्रकार |
| TextSquiggly | `2500` | चयनित टेक्स्ट को स्क्विगली और टिप्पणी करने वाला एनोटेशन प्रकार |
| SearchText | `2700` | डॉक्यूमेंट में फ्रैगमेंट टेक्स्ट खोजने वाला एनोटेशन प्रकार |
| All | `7FFFFFFF` | सभी |

## टिप्पणियाँ

**Learn more**

* [How to annotate documents in C#](https://docs.groupdocs.com/display/annotationnet/Add+annotation+to+the+document)
* [How to add area annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+area+annotation)
* [How to add arrow annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+arrow+annotation)
* [How to add distance annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+distance+annotation)
* [How to add ellipse annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+ellipse+annotation)
* [How to add link annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+link+annotation)
* [How to add point annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+point+annotation)
* [How to add polyline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+polyline+annotation)
* [How to add resource redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+resource+redaction+annotation)
* [How to add text field annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+field+annotation)
* [How to add highlight annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+highlight+annotation)
* [How to add text redaction annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+text+redaction+annotation)
* [How to add replacement annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+replacement+annotation)
* [How to add strikeout annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+strikeout+annotation)
* [How to add underline annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+underline+annotation)
* [How to add watermark annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+watermark+annotation)
* [How to add image annotations in C#](https://docs.groupdocs.com/display/annotationnet/Add+image+annotation)

### संबंधित देखें

* namespace [GroupDocs.Annotation.Options](../../groupdocs.annotation.options/)
* assembly [GroupDocs.Annotation](../../)


