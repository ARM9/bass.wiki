`include "filename"`

Note that this command is parsed in the very first phase, and is only noted here for completeness. It includes another source file in place of this command.

Do not attempt conditional recursion on the same source file, as this will result in an infinite loop which will eventually exhaust all memory.