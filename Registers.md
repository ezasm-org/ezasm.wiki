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

### Explain difference between integer and floating point registers

### Explain `$zero`

### Explain `$pc`

### Explain `$sp`

### Explain `$ra`

### Explain `$arg1` `$arg2` `$arg3` (should these be 0, 1, 2?)

### Explain `$r1` `$r2` `$r3`(should these be 0, 1, 2?)