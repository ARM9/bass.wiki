**Macros**

Macros are supported. They can take zero or more arguments, and name overloading with differing arity is possible. Recursion is supported, but requires conditionals in order to break infinite recursion. Macros must be declared before being used, and can be re-declared later on.

By default, macro parameters are simply the names of the values, and are passed in as defines. It is also possible to specify the type of the parameter, which will cause the invocation to pass the value in as the requested type. Supported types are: define, evaluate and variable.

Example:

```macro seek(offset) {
  origin {offset} & 0x3fffff
  base 0xc00000 | {offset}
}

seek(0xc08000)

macro test(define a, evaluate b, variable c, d) {
  //{d} has no type, so it defaults to "define d"
}

test(1+2, 1+2, 1+2, 1+2)  //{a} = 1+2, {b} = 3, c = 3, {d} = 1+2
```


**Invocation Counter**

Because expanded macros are passed directly to the assembler, a macro with a label name cannot be expanded twice in the same scope, or the label name will be declared twice, resulting in an error. The special token {#} can be used in a label name, where it will be substituted with a numeric value that increments every time a macro is invoked.


**Invocation**

Macros can be invoked with the syntax: macroName(parameter, parameter, ...). If a macro is not matched, there is no error, the literal macroName(...) will be passed along to the assembly phase. Note that macros cannot appear inside expressions: the macro invocation must be the entire statement.



**Stack**

Every time a macro is invoked, a new object stack is created, which will supercede all previous stacks. All macro arguments, as well as any objects declared inside of said macro, are appended to the new stack. When the macro completes execution, said stack is destroyed, and said objects are lost. Note that this does not apply to constants, which must always be placed in the global scope to support forward-declarations.

It is however possible to access the global define scope by prefixing object creation with the global keyword, for example:

```
macro square(value) {
  global evaluate result({value} * {value})
}

square(16)
print "{result}\n"  //prints 256
```