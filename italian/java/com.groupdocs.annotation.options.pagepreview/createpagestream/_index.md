---
title: "CreatePageStream"
second_title: "Riferimento API di GroupDocs.Annotation per Java"
description: "Delegate che definisce il metodo per creare lo stream di anteprima della pagina di output."
type: docs
weight: 10
url: /it/java/com.groupdocs.annotation.options.pagepreview/createpagestream/
---
**Inheritance:**
java.lang.Object, com.aspose.ms.System.Delegate, com.aspose.ms.System.MulticastDelegate
```
public abstract class CreatePageStream extends System.MulticastDelegate
```

Delegate che definisce il metodo per creare lo stream di anteprima della pagina di output.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [CreatePageStream()](#CreatePageStream--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [invoke(int pageNumber)](#invoke-int-) |  |
| [beginInvoke(int pageNumber, System.AsyncCallback callback, Object state)](#beginInvoke-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-) |  |
| [endInvoke(System.IAsyncResult result)](#endInvoke-com.aspose.ms.System.IAsyncResult-) |  |
### CreatePageStream() {#CreatePageStream--}
```
public CreatePageStream()
```


### invoke(int pageNumber) {#invoke-int-}
```
public abstract OutputStream invoke(int pageNumber)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pageNumber | int |  |

**Returns:**
java.io.OutputStream
### beginInvoke(int pageNumber, System.AsyncCallback callback, Object state) {#beginInvoke-int-com.aspose.ms.System.AsyncCallback-java.lang.Object-}
```
public final System.IAsyncResult beginInvoke(int pageNumber, System.AsyncCallback callback, Object state)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| pageNumber | int |  |
| callback | com.aspose.ms.System.AsyncCallback |  |
| state | java.lang.Object |  |

**Returns:**
com.aspose.ms.System.IAsyncResult
### endInvoke(System.IAsyncResult result) {#endInvoke-com.aspose.ms.System.IAsyncResult-}
```
public final OutputStream endInvoke(System.IAsyncResult result)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| result | com.aspose.ms.System.IAsyncResult |  |

**Returns:**
java.io.OutputStream
