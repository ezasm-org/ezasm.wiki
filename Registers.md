In a register-based programming language, it is important to understand what each register is intended for.

## The Temporary and Saved Register Convention
All registers in EzASM work the same, but when collaborating on a project, it is best to have a shared understanding about which register to use in any given circumstance. A great example of this is the distinction between temporary and saved registers. The basic idea is very simple: Saved registers are not changed when a function call happens, but a temporary register might be changed when a function call happens. 

Saved registers are the `s` registers `$s0...$s9` and `$fs0...$fs9`. 

Temporary registers are the `t` registers `$t0...$t9` and `$ft0...$ft9`.

### Example
```
main:
  add $t0 0 4 #load 4 into $t0
  add $s0 0 4 #load 4 into $s0

  call someFunction

  printi $t0 #could be 4, could be something else
  printi $s0 #will be 4 unless someone violated the Temporary/Saved Register Convention
```

## Floating Point vs. Integer Registers
Another way to keep things clean, especially when collaborating on a project, is to separate registers floats are stored in from registers integers are stored in. It's just like the Temporary/Saved Register convention but for floats vs integers. This is necessary because the way floats are stored is different from the way integers are stored, so doing math on both at the same time will usually render useless results.

The float registers are the `f` registers `$ft0...$ft9` and `$fs0...$fs9`.

The integer registers are the other normal registers `$t0...$t9` and `$s0...$s9`.

## The `$zero` Register
`$zero` is a special register that stores a constant 0. There's no good reason to change it, so don't. That way, if you ever need to use the constant 0 but can't use an immediate, you can instead use `zero`.

## The `$pc` Register
`$pc` is another special register, it stands for **Program Counter**. The program counter tells the simulator (or a real machine for that matter) what instruction to run, and it is modified by the branch, jump, and function instructions. It is rarely, if ever, necessary to directly modify `$pc` and doing so carelessly will lead to unexpected program behavior.

## The `$sp` Register
`$sp` is a special register used to manage the top of the stack. It is modified by `push` and `pop`. It is most often used to dereference the top of the stack.

### Example
```
push 10 #$sp decreases by 8 (one word)
printi ($sp) #prints 10
pop $s0 #loads 10 into $s0 and increases $sp by 8 (one word)
```

## The `$ra` Register
`$ra` is a special register used to manage the return address of any function call. If you nest function calls, `$ra` gets pushed to the stack and popped on the next return to allow nesting to return correctly. Like `$pc` it's probably best not to change it manually.

## The `arg` Registers
`$arg1`, `$arg2` and `$arg3` are the function argument registers. Used as input for functions. Write to them if you need to pass something to a function, just be careful not to lose any important data when making nested function calls.

## The `rx` Registers
`$r1`, `$r2` and `$r3` are the function result registers. Write to them in a function if you want that function to return something.