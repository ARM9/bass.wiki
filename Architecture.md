bass is a table-based assembler, which supports multiple architectures, as well as user-defined architectures with appropriate table files provided.

Parsing consists of the following phases:

| Phase               | Description
| :------------------ | :---------------------------------------------------------------------------------------------------------:
| Tokenize            | The tokenize phase will combine all source files, and insert any nested include statements into a single stream of instructions.
| Analyze             | The analyze phase will parse blocks, such as macros and functions, and note where they begin and end.
| Execute             | The execute phase will recurse macro invocations, substitute defines and evaluate conditional expressions.
| Query               | The query phase invokes the execute phase, and computes the values of constants and labels.
| Write               | The write phase invokes the execute phase, uses the previously computed values for constants and labels, and writes to any opened output file.