bass supports built-in functions. The syntax is equivalent to macros, however they are used in expressions rather than as statements, and they always return a numeric value.

Example:
```
seek(0x8000) //this is a macro statement
...
if pc() > 0x8fff { //this is a function used inside an assembler statement
  ...
}
```