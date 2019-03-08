# Welcome to the recursive-readdir-async wiki!
NPM Module to recursive read directory async (non blocking). Returns Promise. Configurable, with callback for extended filtering and progress status. Quiet, NO dependencies.
As non blocking module it is perfect to be used in any javascript based Desktop applications.
>This module uses Promises and can't be used in old javascript engines.

## Main method
The module has the main method:

### list
Returns a Promise object with directory items information

|Name|Field type|Description|
|---|---|---|
|path|_string_|the path to start reading contents|
|options|_Options_|options (mode, recursive, stats, ignoreFolders...)|
|progress|_fnProgressCallback_|callback with item data and progress info for each item|

|Return value|Description|
|---|---|
|File/Folder[]|A Promise array of File/Folder objects|

## Public methods
The module has the next public methods:

### stat
Returns a Promise object with stat information

|Name|Field type|Description|
|---|---|---|
|file|_string_|the fullpath to the file|

|Return value|Description|
|---|---|
|stat|A Promise stat of file|

### readFile
Returns a Promise object with file content data (base64 format)

|Name|Field type|Description|
|---|---|---|
|file|_string_|the fullpath to the file|

|Return value|Description|
|---|---|
|string|A Promise string with content of file|

> Native PATH and FS are exported too as `path` and `fs`.

## Objects
All the objects used by the module are defined here:

### File:

|Field name|Field type|Description|
|---|---|---|
|name|_string_|The filename of the file|
|path|_string_|The path of the file|
|fullname|_string_|The fullname of the file (path & name)|
|extension <sup>1</sup>|_string_|The extension of the file in lowercase|
|isDirectory <sup>2</sup>|_boolean_|Always false in files|
|data <sup>3</sup>|_string_(base64)|The content of the file in a base64 string|
|stats <sup>4</sup>|_[stats](https://nodejs.org/api/fs.html#fs_class_fs_stats)_|The stats (info) of the file|
|error <sup>6</sup>|_error_|If something goes wrong the error comes here|
### Folder:

|Field name|Field type|Description|
|---|---|---|
|name|string|The name of the folder|
|path|string|The path of the folder|
|fullname|string|The fullname of the folder (path & name)|
|extension <sup>1</sup>|string|The extension of the folder in lowercase|
|isDirectory <sup>2</sup>|boolean|Always true in folders|
|content <sup>5</sup>|File/Folder array|Array of File/Folder content|
|error <sup>6</sup>|_error_|If something goes wrong the error comes here|

- <sup>1</sup> exist when extensions = true
- <sup>2</sup> exist when ignoreFolders = false, stats = true, readContent = true, recursive = true or mode = TREE
- <sup>3</sup> exist when readContent = true
- <sup>4</sup> exist when stats = true
- <sup>5</sup> exist when recursive = true and mode = TREE
- <sup>6</sup> exist when an exception has been reached
### Options:
The module an be configured using the next object as parameter.

|Field name|Field type|Description|
|---|---|---|
|mode|_MODE_|The list will return an array of items. The tree will return the items structured like the file system. Default: LIST|
|recursive|_boolean_|If true, files and folders of folders and subfolders will be listed. If false, only the files and folders of the select directory will be listed. Default: true|
|stats|_boolean_|If true a [stats](https://nodejs.org/api/fs.html#fs_class_fs_stats) object (with file information) will be added to every item. If false this info is not added. Default: false|
|ignoreFolders|_boolean_|If true and mode is LIST, the list will be returned with files only. If true and mode is TREE, the directory structures without files will be deleted. If false, all empty and non empty directories will be listed. Default: true|
|extensions|_boolean_|If true, lowercase extensions will be added to every item in the extension object property (file.TXT => info.extension = ".txt"). Default: false|
|deep|_boolean_| If true, folder depth information will be added to every item starting with 0 (initial path), and will be incremented by 1 in every subfolder. Default: false|
|normalizePath|_boolean_|Normalizes windows style paths by replacing double backslahes with single forward slahes (unix style). Default: true|
|realPath|_boolean_|Computes the canonical pathname by resolving ., .. and symbolic links. Default: true|
|include|_string[]_|Positive filter the items: only items which DO (partially or completely) match one of the strings in the include array will be returned. Default: []|
|exclude|_string[]_|Negative filter the items: only items which DO NOT (partially or completely) match any of the strings in the exclude array will be returned. Default: []|
|readContent|_boolean_|Adds the content of the file into the item (base64 format). Default: false|

## Functions

### fnProgressCallback:
When a file or folder has been processed (adding Options) the next Function callback is triggered. It's helpfull to get a progress or work with the array items.

|Field index|Field type|Description|
|---|---|---|
|1|_File/Folder_|The item object with all the required fields|
|2|_number_|The current index in the array/collection of Files and/or Folders|
|3|_number_|The total number of Files and/or Folders|

|Return value|Description|
|---|---|
|true|Removes the current item (File or Folder) from the final array|

## Constants
MODE constants:

### LIST
Should be used in Options when config. module to set the array structure.

### TREE
Should be used in Options when config. module to set the array structure.