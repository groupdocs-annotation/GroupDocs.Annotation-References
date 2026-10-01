---
title: "PreviewOptions"
second_title: "Référence API de GroupDocs.Annotation pour Java"
description: "Représente les options de prévisualisation du document."
type: docs
weight: 11
url: /fr/java/com.groupdocs.annotation.options.pagepreview/previewoptions/
---
**Inheritance:**
java.lang.Object
```
public class PreviewOptions
```

Représente les options de prévisualisation du document.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [PreviewOptions(CreatePageStream createPageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Initialise une nouvelle instance de la classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
| [PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)](#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Initialise une nouvelle instance de la classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions). |
## Méthodes

| Méthode | Description |
| --- | --- |
| [getCreatePageStream()](#getCreatePageStream--) | Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie. |
| [setCreatePageStream(CreatePageStream value)](#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-) | Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie. |
| [getReleasePageStream()](#getReleasePageStream--) | Délégué qui définit la méthode pour supprimer le flux de prévisualisation de page de sortie. |
| [setReleasePageStream(ReleasePageStream value)](#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-) | Délégué qui définit la méthode pour supprimer le flux de prévisualisation de page de sortie. |
| [getWidth()](#getWidth--) | Largeur de la prévisualisation de page. |
| [setWidth(int value)](#setWidth-int-) | Largeur de la prévisualisation de page. |
| [getHeight()](#getHeight--) | Hauteur de la prévisualisation de page. |
| [setHeight(int value)](#setHeight-int-) | Hauteur de la prévisualisation de page. |
| [getPageNumbers()](#getPageNumbers--) | Numéros de page qui seront prévisualisés. |
| [setPageNumbers(int[] value)](#setPageNumbers-int---) | Numéros de page qui seront prévisualisés. |
| [getPreviewFormat()](#getPreviewFormat--) | Format d'image de prévisualisation. |
| [setPreviewFormat(int value)](#setPreviewFormat-int-) | Format d'image de prévisualisation. |
| [getResolution()](#getResolution--) |  |
| [setResolution(int value)](#setResolution-int-) |  |
| [getRenderComments()](#getRenderComments--) | La propriété qui contrôle si les commentaires seront générés dans la prévisualisation. |
| [setRenderComments(boolean value)](#setRenderComments-boolean-) | La propriété qui contrôle si les commentaires seront générés dans la prévisualisation. |
| [getRenderAnnotations()](#getRenderAnnotations--) | La propriété qui contrôle si les annotations seront générées dans la prévisualisation. |
| [setRenderAnnotations(boolean value)](#setRenderAnnotations-boolean-) | La propriété qui contrôle si les annotations seront générées dans la prévisualisation. |
| [getWorksheetColumns()](#getWorksheetColumns--) | Colonnes de feuille de calcul à générer. |
| [getWorksheetColumnsInternal()](#getWorksheetColumnsInternal--) |  |
| [setWorksheetColumns(List<WorksheetColumnsRange> value)](#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) | Colonnes de feuille de calcul à générer. |
| [setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)](#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--) |  |
### PreviewOptions(CreatePageStream createPageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream)
```


Initialise une nouvelle instance de la classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie. |

### PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream) {#PreviewOptions-com.groupdocs.annotation.options.pagepreview.CreatePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public PreviewOptions(CreatePageStream createPageStream, ReleasePageStream releasePageStream)
```


Initialise une nouvelle instance de la classe [PreviewOptions](../../com.groupdocs.annotation.options.pagepreview/previewoptions).

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| createPageStream | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) | Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie. |
| releasePageStream | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) | Délégué qui définit la méthode pour libérer le flux de prévisualisation de page de sortie. |

### getCreatePageStream() {#getCreatePageStream--}
```
public final CreatePageStream getCreatePageStream()
```


Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie.

**Returns:**
[CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) - 
### setCreatePageStream(CreatePageStream value) {#setCreatePageStream-com.groupdocs.annotation.options.pagepreview.CreatePageStream-}
```
public final void setCreatePageStream(CreatePageStream value)
```


Délégué qui définit la méthode pour créer le flux de prévisualisation de page de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [CreatePageStream](../../com.groupdocs.annotation.options.pagepreview/createpagestream) |  |

### getReleasePageStream() {#getReleasePageStream--}
```
public final ReleasePageStream getReleasePageStream()
```


Délégué qui définit la méthode pour supprimer le flux de prévisualisation de page de sortie.

**Returns:**
[ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) - 
### setReleasePageStream(ReleasePageStream value) {#setReleasePageStream-com.groupdocs.annotation.options.pagepreview.ReleasePageStream-}
```
public final void setReleasePageStream(ReleasePageStream value)
```


Délégué qui définit la méthode pour supprimer le flux de prévisualisation de page de sortie.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| value | [ReleasePageStream](../../com.groupdocs.annotation.options.pagepreview/releasepagestream) |  |

### getWidth() {#getWidth--}
```
public final int getWidth()
```


Largeur de la prévisualisation de page.

**Returns:**
int -
### setWidth(int value) {#setWidth-int-}
```
public final void setWidth(int value)
```


Largeur de la prévisualisation de page.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getHeight() {#getHeight--}
```
public final int getHeight()
```


Hauteur de la prévisualisation de page.

**Returns:**
int -
### setHeight(int value) {#setHeight-int-}
```
public final void setHeight(int value)
```


Hauteur de la prévisualisation de page.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getPageNumbers() {#getPageNumbers--}
```
public final int[] getPageNumbers()
```


Numéros de page qui seront prévisualisés.

**Returns:**
int[] -
### setPageNumbers(int[] value) {#setPageNumbers-int---}
```
public final void setPageNumbers(int[] value)
```


Numéros de page qui seront prévisualisés.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int[] |  |

### getPreviewFormat() {#getPreviewFormat--}
```
public final int getPreviewFormat()
```


Format d'image de prévisualisation.

**Returns:**
int -
### setPreviewFormat(int value) {#setPreviewFormat-int-}
```
public final void setPreviewFormat(int value)
```


Format d'image de prévisualisation.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getResolution() {#getResolution--}
```
public int getResolution()
```




**Returns:**
int
### setResolution(int value) {#setResolution-int-}
```
public void setResolution(int value)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### getRenderComments() {#getRenderComments--}
```
public final boolean getRenderComments()
```


La propriété qui contrôle si les commentaires seront générés dans la prévisualisation. État par défaut - true. Maintenant pris en charge uniquement dans les documents MS Word.

**Returns:**
booléen -
### setRenderComments(boolean value) {#setRenderComments-boolean-}
```
public final void setRenderComments(boolean value)
```


La propriété qui contrôle si les commentaires seront générés dans la prévisualisation. État par défaut - true. Maintenant pris en charge uniquement dans les documents MS Word.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | boolean |  |

### getRenderAnnotations() {#getRenderAnnotations--}
```
public final boolean getRenderAnnotations()
```


La propriété qui contrôle si les annotations seront générées dans la prévisualisation. État par défaut - true.

**Returns:**
booléen -
### setRenderAnnotations(boolean value) {#setRenderAnnotations-boolean-}
```
public final void setRenderAnnotations(boolean value)
```


La propriété qui contrôle si les annotations seront générées dans la prévisualisation. État par défaut - true.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | boolean |  |

### getWorksheetColumns() {#getWorksheetColumns--}
```
public final List<WorksheetColumnsRange> getWorksheetColumns()
```


Colonnes de feuille de calcul à générer. La génération se fait dans l'ordre spécifié.

**Returns:**
java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> -
### getWorksheetColumnsInternal() {#getWorksheetColumnsInternal--}
```
public System.Collections.Generic.List<WorksheetColumnsRange> getWorksheetColumnsInternal()
```




**Returns:**
com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange>
### setWorksheetColumns(List<WorksheetColumnsRange> value) {#setWorksheetColumns-java.util.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public final void setWorksheetColumns(List<WorksheetColumnsRange> value)
```


Colonnes de feuille de calcul à générer. La génération se fait dans l'ordre spécifié.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.util.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

### setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value) {#setWorksheetColumnsInternal-com.aspose.ms.System.Collections.Generic.List-com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange--}
```
public void setWorksheetColumnsInternal(System.Collections.Generic.List<WorksheetColumnsRange> value)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | com.aspose.ms.System.Collections.Generic.List<com.groupdocs.annotation.options.pagepreview.WorksheetColumnsRange> |  |

