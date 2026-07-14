# Logic Gates
Logic gates are devices that perform boolean functions. They take input and manipulate it to create an output. There are several types of logic gates. This wiki page will feature the logic gates that are present in LGL. 

<img width="284" height="472" alt="Several logic gates available in LGL" src="https://github.com/user-attachments/assets/558b7ffc-4505-4e68-84a7-96350da1fde9" />

*Several of the logic gates in LGL*. The gates in LGL have two inputs and two outputs. The inputs are at the top. The outputs are at the bottom. Each gate only outputs 1 result. This result is copied onto both output blocks. 

Many of these gates can have inverses (such as NAND, NOR, XNOR). These gates are not in LGL as they can be made from the gates already available by connecting gates and NOT gates. For example, a NAND gate can be created as so: 

<img width="295" height="226" alt="NAND Gate" src="https://github.com/user-attachments/assets/4378ef89-2123-46de-9b3f-2a04052b3624" />

*A NAND gate made in LGL using a NOT gate and an AND gate.*
## NOT Gate
NOT gates are the simplest type of gate. They output the inverse of the input. For example, if the input is 0 (false), the gate outputs 1 (true).

<img width="125" height="223" alt="A NOT Gate" src="https://github.com/user-attachments/assets/b32e26b1-156c-41b2-b4e1-855a5e4c2507" />

### Truth Table
| input 1 | output |
|---------|--------|
| 0       | 1      |
| 1       | 0      |

## AND Gate
AND gates output 1 (true) if both of its inputs are 1 (true). 

<img width="117" height="220" alt="An AND Gate" src="https://github.com/user-attachments/assets/ff70ed42-c05e-4d2c-afbb-93bb3338fb12" />

### Truth Table
| input 1 | input 2 | Output |
|---------|---------|--------|
| 0       | 0       | 0      |
| 1       | 0       | 0      |
| 0       | 1       | 0      |
| 1       | 1       | 1      |

## OR Gate
OR gates output 1 (true) if either (or both) of its inputs is 1 (true). In other words, if one of its inputs is 1 (true), the gate outputs 1 (true).

<img width="115" height="218" alt="An OR Gate" src="https://github.com/user-attachments/assets/6aa21e44-753f-446a-aab8-452d82a44d3d" />

### Truth Table
| input 1 | input 2 | Output |
|---------|---------|--------|
| 0       | 0       | 0      |
| 1       | 0       | 1      |
| 0       | 1       | 1      |
| 1       | 1       | 1      |

## XOR Gate
XOR gates output 1 (true) if either of its inputs is 1 (true). If **both** inputs are 1 (true), it outputs 0 (false). 

<img width="118" height="227" alt="An XOR Gate" src="https://github.com/user-attachments/assets/b4bba03b-c671-4bbe-aff3-2efff53b2d2c" />

### Truth Table
| input 1 | input 2 | Output |
|---------|---------|--------|
| 0       | 0       | 0      |
| 1       | 0       | 1      |
| 0       | 1       | 1      |
| 1       | 1       | **0**  |