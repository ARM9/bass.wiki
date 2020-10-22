**Defines**

Defines can be used to substitute values in expressions. The define keyword allows specifying an exact expression to substitute, whereas the evaluate keyword will evaluate the expression to an integer value. The latter is useful for conditional expressions. Defines must be declared before being used, and can be re-declared later on.

**Example:**

`define x(1 + 2)`

`print "{x}\n"        //prints "1 + 2\n"`

`evaluate x({x} + 3)  //x = evaluate(1 + 2 + 3)`

`print "{x}\n"        //prints "6\n"`

**Invocation**

Defines can be invoked with: `{defineName}`. If a define is not matched, there is no error, the literal `{defineName}` will be passed along to the assembler verbatim.

**Parsing**

Defines are evaluated from right-to-left order, meaning that expressions such as `{x{y}}` will first expand `{y}`, and then the result of that expression, `{x...}`.


**Existence**

It is possible to test if a define has been declared or not by using this special syntax: `{defined name}`

`//create {value} if it does not yet exist`

`if !{defined value} {`

  `define value(...)`

`}`

`{defined name}` is substituted with either **1** (if a define by the given name exists) or **0** (if it does not.)