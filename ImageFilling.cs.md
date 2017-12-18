# **ImageFilling.cs**

## **ImageFilling**
#### Type: Class
#### Others: Static Class
#### Namespace: ABPaint.Tools.Backend

***

## Methods:
### SafeFloodFill
#### Summary: Fills an image with a certain color - based on an x and y.
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|background|`byte[]`|TThe original image.|
|x|`int`|The X where the image will be filled from.|
|y|`int`|The Y where the image will be filled from.
|new_color|`Color`|The new color that will replace the old.
#### Others: Static Method
#### Returns: `Bitmap`

***

### SafeCheckPoint
#### Summary: Checks if this pixel should be filled.
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|bm|`ref Bitmap`|The new bitmap that is being created|
|background|`Bitmap `|The original bitmap.|
|pts|`ref Stack<Point>`|A stack of which pixels are left.|
|x|`int `|The pixel to check's X.|
|y|`int `|The pixel to check's Y.|
|old_color|`Color`|The color before.|
|new_color|`Color`|The new color.|

#### Others: Static Method
#### Returns: `void` 
