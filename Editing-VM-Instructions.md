Editing ASM instructions shouldn't be done unless **absolutely ** necessary. [Read this](https://github.com/bosley/nabla/wiki/Adding-new-instructions) to see how adding new instructions works. Once you are familiar with how adding new instructions works, the steps to modify existing instructions are made clear. 

0. Update bytegen, and the bytegen test
1. Update solace
2. Write a .asm file in solace_code to test the new modifications
3. Update the VM instruction handling 
4. Update the nabla app tests to support the new functionality

As a general rule, no updates to ASM / bytecode should break **ANY** existing functionality / code base.  