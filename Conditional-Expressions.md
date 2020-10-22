bass supports traditional conditional expressions.

Example:
```
define x(16)
while {x} > 0 {
 print "{x}\n"
 evaluate x({x} - 1)
}
if {x} > 16 {
  ...
} else if {x} > 8 {
  ...
} else {
  ...
}
```

Variables and constants can be used in conditional expressions. Just note that variables must be declared before they can be used in expressions. Only constants support forward-declaration.