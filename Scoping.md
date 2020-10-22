Macros, defines, variables and constants can be scoped. This allows reuse of common names like loop and finish inside of parent scopes, without causing declaration collisions. Note that labels are stored as constants, meaning that scoping also applies to labels.

It's also important to understand that for macro scoping, the macro name's scope is determined where the macro is declared, and the actual scope used while executing a macro is determined where the macro is invoked.

Example:
```
variable offset(16)

scope information {
  variable length(32)

  lda #offset //16
  lda #length //32
}

lda #offset //16
lda #information.length //32
```