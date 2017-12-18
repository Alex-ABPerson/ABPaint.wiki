# **Rectangle.cs**

## **Rectangle**
#### Type: Class
#### Others: Inherits Element
#### Namespace: ABPaint.Elements

***


## Properties:

### fillColor 
#### Summary: The color of the rectangle
#### Type: `Color`

***

### borderColor
#### Summary: The color of the border of the rectangle
#### Type: `Color`

***

### BorderSize
#### Summary: The size of the border
#### Type: `int`

***

### IsFilled
#### Summary: If the rectangle is filled
#### Type: `bool`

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

