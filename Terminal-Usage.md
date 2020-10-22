**Usage:**
| OS              |  -                                              
| :-------------: | :-----------------------------------------------------------------------------------------------------:
| Unix / OSX      | `bass [options] [-o target] source [source ...]`
| Windows         | `bass.exe [options] [-o target] source [source ...]`

**Options:**
| Parameter           | Description     
| :-----------------: | :-----------------------------------------------------------------------------------------------------: 
| `-d name[=value]`   | will create a define with the given name, and assign to it either an empty value or the value provided.
| `-c name[=value]`   | will create a constant with the given name, and assign to it either a value of 1 or the value provided.
| `-strict        `   | will abort the assembly process on warnings.
| `-create        `   | will overwrite the target file, if it exists. The default mode is to modify (patch) the target file.
| `-benchmark     `   | will display the time required to assemble the source.
| `-sym file      `   | create a symbol file.