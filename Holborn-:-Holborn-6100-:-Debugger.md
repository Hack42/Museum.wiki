# Holborn
## Holborn 6100
### Debugger

#### Debug prompt: `>`

When ever the debugger discovers a command error (i.e. non hex
input) or an execution error (i.e. double break point) it will
respond with a question mark and the promp (`?>`)

#### Break points

Break points are only effective in RAM, and for instructions.
The given address must be the first byte of an instruction,
since the instruction is replaced by a restart-instruction,
after the commands GO + JUMP and restored when ever a break
point is encoutered.

#### Debug commands

Command items are enclosed in angle brackets (`<>`), the brackets
should not be typed in. Command items are separated by a space 
(` `). Items enclosed in square brackets, enclose optional
quantities.

Commands are terminated and executed by a carriage-return (`CR`)
The "Back-space" will delete one character from the input string
(not from screen), and the "Delete" will delete the entire line.

Abbriviations
```
A1   address         (hex)
A2   address         (hex)
C    data            (hex)
N    number          (hex)
B    base            (hex x 256)
REG  register name
DA   device address  (hex)
```
| Command | Description |
|---|---|
| `C <A1> <A2> <N>` | Compare the contents of two blocks of memory. A1 and A2 are the starting addresses while N specifies the number of bytes |
| `F <A1> <A2> <D>` | Fill memory with data byte D from address A1 to A2 |
| `M <A1> <A2> <N>` | Move memory A2 to A1, N is the block length |
| `S <A1> <D1> <D2> ... <Dn>` | Stores the given data bytes<br>D1 in location A1<br>D2 in location A1 + 1<br>Until<br>Dn in location A1 + n. |
| `D <A1> <N>` | Display the contents of memory locations on the terminal, startging
| `D <A1>` 
| `R` 
| `R <REG>` 
| `
| `
| `
| `
| `
| `
| `
