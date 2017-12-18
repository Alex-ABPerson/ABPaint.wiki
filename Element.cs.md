# **Element.cs**

## **Element**
#### Type: Class
#### Others: Abstract Class
#### Namespace: ABPaint

***

## Properties:

### Width 
#### Summary: The Width of the Element
#### Type: `int`

***

### Height
#### Summary: The height of the Element
#### Type: `int`

***

### zindex
#### Summary: The zindex, compared to all the other elements, of this element.
#### Type: `int`

***

### Visible
#### Summary: The height of the Element
#### Type: `bool`

***

### Top
#### Summary: Gets the top of this element.
#### Type: `int`

***

### Bottom
#### Summary: Gets the bottom of this element.
#### Type: `int`

***

### Left
#### Summary: Gets the left of this element.
#### Type: `int`

***

### Bottom
#### Summary: Gets the right of this element.
#### Type: `int`

***

## Methods:
### ProcessImage
#### Summary: An image of the result of this element.
#### Others: Abstract Method
#### Returns: `Bitmap`

***

### Resize
#### Summary: Changes certain values within the element to adjust to a new size.
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|newWidth|`int`|The new width.|
|newHeight|`int`|The new height|
#### Others: Abstract Method
#### Returns: `void`

