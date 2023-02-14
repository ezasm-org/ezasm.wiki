## EzASM
EzASM is an interpreted assembly-like language created for the purpose of instruction on computer organization. A step down from C, EzASM has many of the creature comforts of a modern high-level language such as builtin terminal functions, function calls via labels, stack allocation, heap allocation, pointer dereferencing, and more. The intention of this language is not to be fast or efficient, rather to be instructive and help students and enthusiastic individuals learn about assembly languages without getting thrown in the deep end into x86.

Built on Java 17, the language hosts its own text editor with syntax highlighting, emulator, register view, and memory view* combined in a rich graphical user interface. There is also a windowless mode where the program will run headless and act like a typical interpreted program*.

Instructions for the EzASM assembly language include:

## Arithmetic Instructions
There are instructions to do simple integer arithmetic.
- `add output input1 input2`
- `sub output input1 input2`
- `mul output input1 input2`
- `div output input1 input2`
- `inc output input` : increment the value given by 1
- `dec output input` : decrement the value given by 1

## Bitwise Instructions
There are instructions to do simple bitwise arithmetic.
- `and output input1 input2`
- `or  output input1 input2`
- `xor output input1 input2`
- `not output input1 input2`
- `sll output input1 input2` : "Shift left logical" instruction
- `srl output input1 input2` : "Shift right logical" instruction

## Branch Instructions
There are instructions to do branching and function calls.
- `j    input` : jumps to the given `program counter`
- `jump input` : jumps to the given `program counter`
- `jal  input` : stores the current `return address` onto the stack and then jumps to the given `program counter`
- `call input` : stores the current `return address` onto the stack and then jumps to the given `program counter`
- `return` : returns to the currently stored `return address` and then pops the old `return address` off of the stack

## Memory Instructions
- `push input` : stores the given value onto the stack and then decrements (grows) the `stack pointer`
- `pop  input` : retrieves a value from the stack and then increments (shrinks) the `stack pointer`

## Terminal Instructions
- `printi input` : prints the given input to the terminal as an integer
- `printf input` : prints the given input to the terminal as a float
- `printc input` : prints the given input to the terminal as an ASCII character
- `prints input1 input2` : prints up to `input2` characters of the given string address to the terminal until a null terminator is reached

- `readi output` : reads the given input to the terminal as an integer
- `readf output` : reads the given input to the terminal as a float
- `readc output` : reads the given input to the terminal as an ASCII character
- `reads input1 input2` : reads from the terminal a string of up to `input2` length into the address of `input1`
- `readline input1 input2` : reads from the terminal a string of up to `input2` length into the address of `input1` until a newline character










* = feature in progress