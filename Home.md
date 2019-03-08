# Welcome to the recursive-readdir-async wiki!
NPM Module to recursive read directory async (non blocking). Returns Promise. Configurable, with callback for extended filtering and progress status. Quiet, NO dependencies.
As non blocking module it is perfect to be used in any javascript based Desktop applications.
>This module uses Promises and can't be used in old javascript engines.
## Main methods
The module has the next methods:

|list|Returns a javascript object with directory items information (non blocking async with Promises)|
|---|---|

### Parameters:

|Name|Type|Description|
|---|---|---|
|path|_string_|the path to start reading contents|
|options|_Options_|options (mode, recursive, stats, ignoreFolders...)|
|progress|_fnCallback_|callback with item data and progress info for each item|

### Returns:

An array of File/Folder objects

## DTO objects
The returned array contains `File` and `Folder` objects with the next structure:
### File:

|Field name|Field type|Description|
|---|---|---|
|name|string|The filename of the file|
|path|string|The path of the file|
|fullname|string|The fullname of the file (path & name)|
|extension <sup>1</sup>|string|The extension of the file in lowercase|
|isDirectory <sup>2</sup>|boolean|Always false in files|
|data <sup>3</sup>|string(base64)|The content of the file in a base64 string|
|stats <sup>4</sup>|[stats](https://nodejs.org/api/fs.html#fs_class_fs_stats)|The stats (info) of the file|
### Folder:

|Field name|Field type|Description|
|---|---|---|
|name|string|The name of the folder|
|path|string|The path of the folder|
|fullname|string|The fullname of the folder (path & name)|
|extension <sup>1</sup>|string|The extension of the folder in lowercase|
|isDirectory <sup>2</sup>|boolean|Always true in folders|
|content <sup>5</sup>|File/Folder array|Array of File/Folder content|

### Options:

|Field name|Field type|Description|
|---|---|---|
|mode|LIST TREE|The list will return an array of items. The tree will return the items structured like the file system. Default: list|
 
- <sup>1</sup> exist when extensions = true
- <sup>2</sup> exist when ignoreFolders = false, stats = true, readContent = true, recursive = true or mode = TREE
- <sup>3</sup> exist when readContent = true
- <sup>4</sup> exist when stats = true
- <sup>5</sup> exist when recursive = true and mode = TREE