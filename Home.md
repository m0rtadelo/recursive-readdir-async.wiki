# Welcome to the recursive-readdir-async wiki!
## Relational table
This table shows the relation between components, options, etc.:

|Object|Field name|Field type|Shows|
|---|---|---|---|
|File/Folder|name|string|Ever|
|File/Folder|path|string|Ever|
|File/Folder|fullname|string|Ever|
|File|extension|string|if extensions|
|File/Folder|isDirectory|boolean|if ignoreFolders, stats, recursive or mode TREE|
|File|data|string(base64)|if readContent|
|File|stats|stats|if stats|
|Folder|content|File/Folder|if mode TREE and recursive|
