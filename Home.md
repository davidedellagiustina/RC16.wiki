# Assembly syntax

There are few, strict rules:
 - There are two sections, the `.data` and `.prgm` ones. Data sections must come before the program section.
 - Labels are formatted as `&label` and followed by a `=` sign if the data is on the same line (this can be done only in `.data` section!).
 - Every instruction is formatted as follows: `instr: arg1, arg2, arg3`. Every instruction is made of 3 letters, followed by an `s` if you want to update the flags (allowed only in operation that involve the ALU), followed by an optional conditional (two letters).
 - Comments can be written with a trailing `#`.
 - BE CAREFUL! When using the `put` command, the loaded address MUST be declared inside the `.data` section.