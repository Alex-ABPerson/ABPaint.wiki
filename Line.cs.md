# **Line.cs**

## **Line**
#### Type: Class
#### Others: Inherits Element
#### Namespace: ABPaint.Elements

***

## Properties:

### color 
#### Summary: The color of the line
#### Type: `Color`

***

### EndPoint
#### Summary: The end coordinates of the line
#### Type: `Point`

***

### StartPoint
#### Summary: The start coordinates of the line
#### Type: `Point`

***

### Thickness
#### Summary: The thinkness of the line
#### Type: `int`

***

### BeforeResizeStart
#### Summary: The coordinates of the line before resizing starts
#### Type: `Point`

***

### BeforeResizeEnd
#### Summary: The coordinates of the line after resizing starts
#### Type: `Point`

***

### BeforeResizeWidth
#### Summary: The width of the line before resizing starts
#### Type: `int`

***

### BeforeResizeHeight
#### Summary: The width of the fill content
#### Type: `int`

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

