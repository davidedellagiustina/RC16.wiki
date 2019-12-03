There are few, strict rules:
 - There are two sections, the `.data` and `.prgm` ones. Data sections must come before the program section.
 - Labels are formatted as `&label` and followed by a `=` sign if the data is on the same line (this can be done only in `.data` section!).
 - Every instruction is formatted as follows: `instr: arg1, arg2, arg3`. Every instruction is made of 3 letters, followed by an `s` if you want to update the flags (allowed only in operations that involve the ALU), followed by an optional conditional (two letters). There must be only one instruction per row.
 - You can recall a certain label (for using it in a `put`, `set` or`jmp` command) using the syntax `$label`.
 - Comments can be written with a trailing `#`, but they cannot be placed at the end of a line (i.e. a line containing a comment must not contain also an instruction before the comment).
 - BE CAREFUL! When using the `put` command, the loaded address MUST be declared inside the `.data` section.

Available registers: `R0-R7`, `SP=R5`, `LR=R6`, `PC=R7`.

Available conditionals: `AL` (always), `EQ` (equal), `NE` (not equal), `LT` (less than), `LE` (less or equal), `GT` (greater than), `GE` (greater or equal), `VS` (ALU overflow), `VC` (no ALU overflow), `CS` (carry set), `CC` (carry clear).

Instruction set: `PUT`, `SET`, `MOV`, `LDR`, `STR`, `ADD`, `SUB`, `AND`, `ORR`, `EOR`, `LSL`, `LSR`, `ASR`, `CMP`, `PRT`, `JMP`, `PSH`, `POP`, `CAL`, `RET`, `NOP`, `HLT`.