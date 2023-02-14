## Binary Operations
Most arithmetic instructions follow a similar format: 
`<instruction> <output> <input1> <input2>`
- `<output>` can be a register or a pointer dereference.
- `<inputx>` can be a register, pointer dereference or immediate value.

The value of the operation when performed on inputs 1 and 2 will be stored to the output.

Instructions that follow this format are `add, sub, mul` and `div`. There are also bitwise operations which follow this same format `and, or, xor, sll` and `slr`. `sll` and `slr` are bit shifting left and right respectively.

### Example: 
>`add $t0 $zero 2` will store the sum of the contents of register `$zero` (typically 0) and 2 to the `$t0` register. 

## Unary operations with two inputs
Instructions of this type follow this format:
`<instruction> <ouput> <input>`
- `<output>` can be a register or a pointer dereference.
- `<input>` can be a register, pointer dereference or immediate value.

The sole instruction in this category,`not`, stores the inverse of the input to the output.

## Unary operations with one input
The unary operations follow this format:
`<instruction> <target>`
- `<target>` can be a register or a pointer dereference.
There are two instructions in this category: `inc` and `dec`. They increment or decrement the target
