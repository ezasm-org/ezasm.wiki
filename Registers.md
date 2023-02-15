In a register-based programming language, it is important to understand what each register is intended for.

### The Temporary and Saved Register Convention
All registers in EzASM work the same, but when collaborating on a project, it is best to have a shared understanding about which register to use in any given circumstance. A great example of this is the distinction between temporary and saved registers. The basic idea is very simple: Saved registers are not changed when a function call happens, but a temporary register might be changed when a function call happens. 

Saved registers are the `s` registers `$s0...$s9` and `$fs0...$fs9`. 

Temporary registers are the `t` registers `$t0...$t9` and `$ft0...$ft9`.

#### Example
```
main:
  add $t0 0 4 #load 4 into $t0
  add $s0 0 4 #load 4 into $s0

  call someFunction

  printi $t0 #could be 4, could be something else
  printi $s0 #will be 4 unless someone violated the Temporary/Saved Register Convention
```

### Floating Point vs. Integer Registers
Another way to keep things clean, especially when collaborating on a project, is to separate places floats are stored from places integers are stored. It's just like the Temporary/Saved Register convention but for floats vs integers.

The float registers are the `f` registers `$ft0...$ft9` and `$fs0...$fs9`.

The integer registers are the others `$t0...$t9` and `$s0...$s9`.

### The `$zero` Register
`$zero` is a special register that stores a constant 0. There's no good reason to change it, so don't. That way, if you ever need to use the constant 0 but can't use an immediate, you can instead use `zero`.

### The `$pc` Register
`$pc` is another special register, it stands for **Program Counter**. The program counter tells the simulator (or a real machine for that matter) what instruction to run, and it is modified by the branch, jump, and function instructions. It is rarely, if ever, necessary to directly modify `$pc` and doing so carelessly will lead to unexpected program behavior.

### The `$sp` Register
`$sp` is a special register used to manage the top of the stack. It is modified by `push` and `pop`. It is most often used to dereference the top of the stack.

#### Example
```
push 10 #$sp decreases by 8 (one word)
printi ($sp) #prints 10
pop $s0 #loads 10 into $s0 and increases $sp by 8 (one word)
```

### Explain `$ra`

### Explain `$arg1` `$arg2` `$arg3` (should these be 0, 1, 2?)

### Explain `$r1` `$r2` `$r3`(should these be 0, 1, 2?)