Labels without names can be created using `-` and `+`.

Example:

```
-; beq +; lsr; dex; bne -; +

-; bra ++  //A: go to D
-; bra +   //B: go to C
+; bra -   //C: go to B
+; bra --  //D: go to A
```

**Invocation:**

The previous `-` label can be referenced with `-`, and the next `+` label can be referenced with `+`.

The second to last `-` label can be referenced with `--`, and the second to next `+` label can be referenced with `++`.

Deeper scoping is not supported: you will have to switch to named labels at this point.