Initially, each source file specified on the terminal is loaded in. For each source file, all tabs (`\t`) and carriage returns (`\r`) are converted to spaces, and each line is split by line feeds (`\n`). Next, each line is clipped at the first appearance of a comment marker (`//`). Then, each line is split by any semicolons (`;`) not appearing inside of quoted strings. That is to say, semicolons can be used inside of quoted strings. Using semicolons outside of strings splits the line into multiple statements. The semicolon acts as a statement separator, and not as a statement terminator, meaning that a semicolon is not required at the end of each line. Finally, if the statement is an include directive, the source file parser will be invoked recursively to load in nested source files.



**Names**

Macros, defines, scopes, variables and constants must be in the following format:

`[_A-Za-z][_A-Za-z0-9.]*`



**Numbers**

Valid numbers must be in one of the following formats:

| Type       | Format
| :--------- | :------------: 
| integer    | `[0-9]+`
| binary     | `0b[01]+`
| octal      | `0o[0-7]+`
| hex        | `0x[0-9a-f]+`
| binary     | `%[01]+`
| hex        | `$[0-9a-f]+`

Numbers may be prefixed with `-` or `+` if desired.

Numbers may also use `'` as a digit separator. For example:

`123'456'789  //same as 123456789`

`0b1001'0110  //same as 0b10010110`



**Strings**

Strings are surrounded by double-quotes. They support the following escape sequences:

| Character            | Escape Sequence
| :------------------- | :--------------:
| backslash `\`        |  `\\`
| single-quote `'`     | `\s`
| double-quote `"`     | `\d`
| block-separator `;`  | `\b`
| line-feed `'`        | `\n`


**Characters**

Characters are surrounded by single-quotes, and evaluate to integer values which can be used inside of expressions. They support the same escape sequences as strings.

Note that characters are not escaped for block tokenization. That means you must use `'\b'` instead of `';'` to avoid splitting the character into two separate statements.