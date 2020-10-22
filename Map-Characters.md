```map 'char' [, value] [, length]```

Modifies the mappings for strings passed to `db`, `dw`, etc. This can be used to map strings to custom tilemaps that do not follow traditional ASCII values.

char is the first value to modify, value is the value to map said char to, and length can be used for contiguous entries. For instance, if A-Z appear sequentially, give a value of 26 for the length, to avoid having to declare 26 separate assignments. Each step of length increments both the char and value by exactly one, so the characters must be contiguous with both ASCII and your custom map for this to work.

If you wish to restore the table to its default ASCII values, use the following command:

`map 0, 0, 256`