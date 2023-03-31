## Arithmetic Instructions
There are instructions to do simple integer arithmetic. `add two inputs and store them into an output`
- `add output input1 input2`
- `sub output input1 input2`
- `mul output input1 input2`
- `div output input1 input2`
- `mod output input1 input2`
- `inc inputOutput` : increment the value given by 1
- `dec inputOutput` : decrement the value given by 1

Note: A secondary set of instructions exist for doing such operations on floats. `addf, subf, mulf, divf, modf, incf` and `decf` exist to do the basic arithmetic operations on inputs containing floats.

Note 2: Be careful when doing math with both integers and floats. Adding an int to a float will cause undefined behavior. Make sure you know what you're working with in each register. You can use `ftoi` (float-to-int) to convert a float to an integer while discarding the decimal portion and `itof` (int-to-float) turn an integer into a float.

## Bitwise Instructions
There are instructions to do simple bitwise arithmetic. `bitwise exclusive or`
- `and output input1 input2`
- `or  output input1 input2`
- `xor output input1 input2`
- `not output input1 input2`
- `sll output input1 input2` : "shift left logical" instruction
- `srl output input1 input2` : "shift right logical" instruction

## Function Instructions
There are instructions to do with function calls. `call function1`
- `j    input` : jumps to the given `program counter`
- `jump input` : jumps to the given `program counter`
- `jal  input` : stores the current `return address $ra` and `file identifier $fid` onto the stack and then jumps to the given `program counter`
  - increments the stack pointer by `2 * word size`
- `call input` : stores the current `return address$ra` and `file identifier $fid` onto the stack and then jumps to the given `program counter`
  - increments the stack pointer by `2 * word size`
- `return`     : returns to the currently stored `return address`  and then pops the old `return address $ra` and `file identifier $fid` off of the stack
- `exit input` : stores the input to `$r0` and terminates the program
- `import "relative/path/to/file"` : attempts to import code from the file at the given relative path
  - **labels within imported files can only be accessed using `call`/`jal`**
  - looks for a file using absolute path if running anonymously
  - produces an error if the file is unable to be read, contains invalid code, or contains a label which has already been defined

Note: Jump instructions will throw an InvalidProgramCounterException when attempting to jump to an address outside the current program's code.

## Branching Instructions
There are instructions to do with conditional branches. `branch if less than`
- `blt input1 input2 input3` : jumps to `input3` if `input1` is less than `input2`
- `ble input1 input2 input3` : jumps to `input3` if `input1` is less than or equal to `input2`
- `bgt input1 input2 input3` : jumps to `input3` if `input1` is greater than `input2`
- `bge input1 input2 input3` : jumps to `input3` if `input1` is greater than or equal to `input2`
- `beq input1 input2 input3` : jumps to `input3` if `input1` is equal to `input2`
- `bne input1 input2 input3` : jumps to `input3` if `input1` is not equal to `input2`

## Comparison Instructions
There are instructions to do with conditional branches. `set if less than`
- `slt input1 input2 input3` : stores a `1` in `input1` if `input2` is less than `input3`, `0` otherwise
- `sle input1 input2 input3` : stores a `1` in `input1` if `input2` is less than or equal to `input3`, `0` otherwise
- `sgt input1 input2 input3` : stores a `1` in `input1` if `input2` is greater than `input3`, `0` otherwise
- `sge input1 input2 input3` : stores a `1` in `input1` if `input2` is greater than or equal to `input3`, `0` otherwise
- `seq input1 input2 input3` : stores a `1` in `input1` if `input2` is equal to `input3`, `0` otherwise
- `sne input1 input2 input3` : stores a `1` in `input1` if `input2` is not equal to `input3`, `0` otherwise

## Memory Instructions
Basic memory functionality. `alloc memory for a data structure`
- `push input` : stores the given value onto the stack and then decrements (grows) the `stack pointer`
- `pop  input` : retrieves a value from the stack and then increments (shrinks) the `stack pointer`
- `load  output input` : loads the value at the given address into the given output
- `store output input` : stores the value given at the output address
- `alloc output input` : allocates `input` bytes and returns a pointer to the allocation
- `move output input` : move the contents of `input` to `output`

Note: Memory instructions will throw a SimulationAddressOutOfBoundsException when attempting to read or write to an address outside of the program's memory space. See: [Structure](https://github.com/ezasm-org/EzASM/wiki/Structure)

## Terminal Instructions
Terminal input and output. `read from and print to the terminal`
- `printi input` : prints the given input to the terminal as an integer
- `printf input` : prints the given input to the terminal as a float
- `printc input` : prints the given input to the terminal as an ASCII character
- `prints input1 input2` : prints up to `input2` characters of the given string address to the terminal until a null terminator is reached
- `prints input1` : prints the given string address to the terminal until a null terminator is reached

- `readi output` : reads the given input to the terminal as an integer
- `readf output` : reads the given input to the terminal as a float
- `readc output` : reads the given input to the terminal as an ASCII character
- `reads input1 input2` : reads from the terminal a string of up to `input2` length into the address of `input1`
- `reads input1` : reads from the terminal a string into the address of `input1`
- `readln input1 input2` : reads from the terminal a string of up to `input2` length into the address of `input1` until a newline character
- `readln input1` : reads from the terminal a string into the address of `input1` until a newline character
