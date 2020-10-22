`output "filename" [, create]`

This command can be used in place of the `-o filename [-create]` command-line argument, or in addition to it, and can open multiple files sequentially for output (only one output file can be open at a time.) The create parameter, if specified, states to overwrite the target file if it already exists. Otherwise, the file is opened in modification mode.