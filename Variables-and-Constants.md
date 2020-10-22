Variables and constants hold integer values. Variables must be declared before being used, but can be redefined. Constants can be used before their declaration, but subsequently cannot be redefined. Labels are stored as constants.

Example:

```
variable x(16)
lda #x  //16

variable x(32)
lda #x  //32

lda #y  //64
constant y(64)
```

The way bass treats numeric literals when an instruction can take several different operand sizes is to:

 - Assemble a 4 digit hexadecimal number (`$0001`) to 2 bytes (`01 00`, little endian), regardless of the magnitude of the number.
 - Assemble a 16 digit binary number (`%0000000000000001`) to 2 bytes (`01 00`), regardless of the magnitude of the number.
 - Assemble a base 10 number into the largest operand size.

Constants are converted to 64 bit integers internally by the assembler. This generally results in constants being used as operands expanding to the largest available size.
Defines expand to their assigned value, verbatim.

_TODO this may actually be accidental, alluded by the fact that table order gives operand sizes their "priority"._

Example

```
constant x($80)
lda x  // af 80 00 00
lda #x // a9 80 00

define y($0080)
lda {y}   // ad 80 00
lda.b {y} // a5 80
lda.w {y} // ad 80 00

lda #{y}   // a9 80 00
lda.b #{y} // a9 80
lda.w #{y} // a9 80 00

define z($0870)
lda {z}  // ad 70 08
lda #{z} // a9 70 08
```