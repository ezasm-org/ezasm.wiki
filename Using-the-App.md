## Modes
There are three modes to run EzASM in, they are:
* GUI Mode: Full editor and simulation experience, plenty of information about the state of the running program and stepwise execution.
* CLI Interactive Mode: You can put in instructions one at a time and have them execute one at a time.
* CLI File Mode: Run a file of EzASM code without the simulator GUI. Good for just running a file to see what it does, or testing correctness of an output without worrying about what's happening inside.

## The GUI

### The Editor
Front and center there is an editor for your code, it has syntax highlighting and will highlight each line as it happens when you run the simulator.

### The Register Table
To the right you have a list of all the registers and their values. This table will update in real time as your program runs.

### Toolbar
At the top of the main panel there is the toolbar, with buttons to control simulation.
* Start - start the simulation of your program.
* Stop - stop the simulation of your program. Registers will not reset when you hit stop (but they will reset if you then hit start)
* Pause - pause the simulation of your program if it is running.
* Resume - pause the simulation of your program if it is paused.
* Step - execute the next instruction in your program if it is paused.
* Reset - stop the execution of your program if it is running or paused, reset all registers to their default values.

## Launch options

### Memory Size

### Windowless

### Word Size

### Source File

### Input File

### Output File