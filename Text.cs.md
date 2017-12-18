# **Text.cs**

## **Text**
#### Type: Class
#### Others: Inherits Element
#### Namespace: ABPaint.Elements

***

## Properties:

### mainText 
#### Summary: The text
#### Type: `string`

***

### fnt
#### Summary: The font
#### Type: `Font`

***

### clr
#### Summary: The color
#### Type: `Color`


***

## Methods:
### ProcessImage
#### Summary: An image of the result of this element.
#### Others: Overide Method
#### Returns: `Bitmap`

***

### Resize
#### Summary: Changes certain values within the element to adjust to a new size.
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|newWidth|`int`|The new width.|
|newHeight|`int`|The new height|
#### Others: Overide Method
#### Returns: `void`

***

### MeasureText
#### Summary: When resizing, it shows how big the text should be
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|Text|`string`|The text|
|Font|`Font`|The font|
#### Others: Static Method
#### Returns: `Size`