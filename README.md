# NAND to CPU
An exploration of computer architecture and digital logic, creating a programmable computing machine using nothing but primitive NAND gates.

## Overview
Beginning with fundamental Boolean logic, this project will explore the components that make up a small computing unit, deriving them starting with a primitive logic gate: the NAND gate. Starting with the derivation of other primitive logic gates, the project will slowly combine into small arithmetic circuits, such as multi-bit adders. From that point, it will combine to create the backbone components of a computer, such as an ALU, memory, or memory registers. 

The emphasis of this project is on demonstrating and exploring what it means for a logic gate to be "functionally complete," documenting the engineering decisions along the way.
## Objectives
- Explore Boolean algebra and digital logic design.
- Construct fundamental logic gates using only NAND gates.
- Design and implement arithmetic circuits, such as half-full adders
- Develop an ALU capable of performing arithmetic and logical operations
- Design a CPU architecture with registers, memory, and a control unit
- Define a custom instruction set architecture (ISA)
- Execute programs written in a custom assembly language
- Explore hardware description languages and physical implementation*
## Planned Architecture
The computer created here is planned to use an 8-bit structure, with the following important components
### Arithmetic Logic Unit (ALU)
This is the unit responsible for arithmetic (addition/subtraction) and logic calulations
### Registers
These provide temporary data storage during program execution
### Program Counter/Clock
A small clock to count where in the program execution currently stands. This counter is able to be overwritten during execution in order to allow for basic loops/branching programs.
### Programmable Memory
A section of memory dedicated to storing instructions and data. 
### Control Unit
The "brains" of the machine, dedicated to decoding instructions from the memory and executing those instructions in sequence.
## Tools
- Logisism Evolution
  - Used for digital logic design and simulation
- Git/Github
  - Used for documentation and version control

## Motivation
As a former student of computer science, I wanted to explore the fundamentals behind computers while continuing to challenge my own thinking. Inspired by the game Turing Complete published by LevelHead, I wanted to try my own crack and deriving a Turing complete computer and the challenges that accompany that. 

NAND gates were chosen specifically because of the discussion behind them in classes. When exploring circuitry and logic gates in computer architecture classes in university, NAND gates were used as the primary gate, with explanations on being "functionally complete." This project is part of my way of exploring what that means. 
