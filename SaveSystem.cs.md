# **SaveSystem.cs**

## **SaveData**
#### Type: Class
#### Namespace: ABPaint.Tools.Backend

***

## Properties



### imageElements
#### Summary: A list of all the elements in the image
#### Type: `List <element>`

***

### imageSize
#### Summary: The Size of the Image
#### Type: `Size`

***

### topZIndex
#### Summary: The highest z-index
#### Type: `int`

***

## **SaveSystem**
#### Type: Class
#### Others: Static Class
#### Namespace: ABPaint.Tools.Backend

***

## **Properties:**

### savedata 
#### Summary: The Save Data
#### Type: `SaveData`

***

### currentFile
#### Summary: The currentFile name
#### Type: `string`

***

## Methods:
### LoadFile
#### Summary: Loads a file into the `currentFile` property
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `void`

***

### SaveFile
#### Summary: Loads a file into the `currentFile` property
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `void`

***

### LoadData
#### Summary: Loads data from a JSON into `savedata`
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|data|`string`|The data!|
#### Others: Static Method
#### Returns: `void`

***

### SaveData
#### Summary: Returns the data
#### Others: Static Method
#### Returns: `string`

***

### ImportFile
#### Summary: Passes the path to ImportData
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `void`

***

### ExportFile
#### Summary: Passes the path to ExportData
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `void`

***

### ImportData
#### Summary: Takes the path and returns the contents in an Image.
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `Image`

***

### ExportData
#### Summary: Turns the data into a file
#### Parameters: 
|Name|Type|Description|
|----|----|-----------|
|path|`string`|The path of the file.|
#### Others: Static Method
#### Returns: `void`
