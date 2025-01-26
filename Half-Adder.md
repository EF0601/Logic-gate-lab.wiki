# Half Adder
## What is it?
A half adder is a digital logic circuit that performs binary addition of two single-bit binary numbers. It has two inputs, A and B, and two outputs, SUM and CARRY. The half adder can be implemented using basic gates such as XOR and AND gates. 

_Credit: [GeeksForGeeks](https://www.geeksforgeeks.org/half-adder-in-digital-logic/)_
## Materials
You can make a simple half adder with the following:
- XOR Gate
- AND Gate
- 2 Switches
<img width="227" alt="Basic Half Adder" src="https://github.com/user-attachments/assets/d3a4b1b2-ea43-4168-8d2e-999e738ae61c" />

## How?
The AND gate shows the "carry over" while the XOR gate shows the sum. Carry over shows the tens digit of a binary number. 

### Truth table
The truth table of the circuit is shown here:
| Inputs      | Outputs      |
| ------------- | ------------- |
| 0,0 | 0,0 |
| 1,0 | 0,1 |
| 0,1 | 0,1 |
| 1,1 | 1,0 |

Where in the outputs column, the first digit from the left is the tens place and the right-most digit is the ones place.

_[EF0601](https://www.github.com/EF0601) contributed to this article._