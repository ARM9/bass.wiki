It is possible to create a new scope that matches the name of the macro when a macro is invoked, which is destroyed when the macro terminates. This is effectively a short-hand syntax for specifying a macro and then a scope inside of the macro.

Example:

```
macro unscoped() {
  variable x(16)
}

unscoped(); print x, "\n"

macro scope scoped() {
  variable x(16)
}

scoped(); print scoped.x, "\n"
```

The scope keyword is placed after the macro keyword to signify that the scope applies to the macro invocation, rather than to the macro declaration.