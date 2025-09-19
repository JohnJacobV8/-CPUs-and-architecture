# CPUs and their Architecture

In my certification in Fundamentals of Programming and Software Engineering at Platzi, I explored a topic present in every device we use daily: the CPU (Central Processing Unit).

From computers and mobile phones to ATMs and car dashboards, the CPU is the technological brain that makes it possible to execute operations, store information, and manage processes thanks to millions of transistors and electronic circuits.

## What role do transistors play in a CPU?
Transistors are the fundamental electronic components: through the flow of electronic pulses in these semiconductors, they perform calculations and mathematical operations. They also move, store, and modify information, as well as make decisions according to the programmed logic of the device.

Processing speed is measured in Hertz (Hz).  
In electronics, one Hertz represents one switching cycle per second: the opening and closing of a transistor that allows or blocks the current flow.

- 1 Hz = 1 cycle per second  
- MHz / GHz = millions or billions of cycles per second  

## How are CPUs manufactured?
The base material is silicon (element 14 in the periodic table), extracted from sand.  
It is melted and formed into a crystal called a wafer, which is then processed with extreme ultraviolet lithography (EUV), a cutting-edge technology developed mainly by ASML in the Netherlands.

This laser prints transistors at the atomic scale: only 10 to 25 atoms apart, distances invisible to the human eye.

## What role does temperature play?
As current flows through CPU semiconductors and the copper threads of the motherboard, higher speed means higher current which produces more heat.  
That is why CPUs require heatsinks and fans to keep the system stable and prevent heat from limiting performance.

## What types of memory does a CPU use?
The CPU needs different levels of memory depending on speed and capacity:

- Registers and cache: ultra-fast (1–20 ns), but very limited.  
- RAM: slower than cache (~70 ns), but with greater capacity.  
- Hard drives or SSDs: much slower, all their information must first move into RAM before being used by the CPU.

## Main CPU Architectures
An architecture is the internal design that defines how a CPU organizes and executes instructions.

- x86: common in personal computers.  
- RISC: simplified instruction set, widely used in servers.  
- ARM: designed for mobile devices and laptops, optimized for energy efficiency.  

There are also techniques like speculative execution, which anticipate frequent tasks to speed up processes, though they may pose security risks.

## CPU Cores
A core is like a brain within the brain: each core can execute instructions independently, enabling parallel processing.

CPU evolution happened in three ways:  
1. Reducing transistor size.  
2. Increasing current flow per unit of time (more speed means more heat).  
3. Adding multiple cores inside the same chip, allowing more tasks simultaneously.

Example: Intel Core i3, i5, and i7 share the same architecture, but differ in the number of active cores and in the validation processes.

## Assembly Language
Assembly is the language that translates human operations into direct CPU instructions.

In daily programming, developers write in languages like Python or Java. The compiler translates that code into assembly, which is then converted into binary instructions (ones and zeros).

Example:  
A = 1  
B = 2  
C = A + B  

- The CPU stores A and B in RAM.  
- Transistors perform the addition.  
- The result (C) is stored in another memory location.

## Conclusion
CPUs are a modern engineering marvel: atoms of silicon, millions of transistors, and physical principles working together to make everything digital function, solving problems and making our lives easier.

John López  

Visit my GitHub: https://github.com/JohnJacobV8  
Connect with me on LinkedIn: https://www.linkedin.com/in/johnjacobv8  
English C1 (advanced professional)  

<img width="1024" height="1024" alt="CPUarquitecture" src="https://github.com/user-attachments/assets/93b82950-0b20-4423-b3d4-8ed9b733758b" />

