I am pretty resistant to adding new instructions at this point but if new instructions need to be made, this is how it is done. This is more for reference so when it needs to be done it gets done correctly. 

References to where files are stored are accurate as of the writing of this document. (4/27/2020)

0. Add the new instruction ID to /nabla/src/libc/vm/VmInstructions.h. It is important that the lower two bits of the instruction id are '00' A list of used instructions and available instructions can be found in the /docs directory. The reason for this is that the instructions are keyed off of 6 bits, with the lower two used to help identify what form that instruction takes so it can be decoded properly. 

1. Add method to the _bytegen_ class (/nabla/src/libcpp/). The method should either return a vector of uint_8 or an Instruction struct. Any fields for the instruction not used should be populated with '0xFF'

2. Write a CPPUTest in that will help ensure that changes to the bytegen in the future don't break anything. The current tests for bytegen exist in /nabla/src/apps/solace/tests. The tests for bytegen exist here as currently under the solace app to ensure they are built when they are used. Once development of the HLL get underway, the location may change. The test name should be similar to the tests that already exist (with the name of the new instruction in the file name post-fixed with the word 'Tests'). Obviously, these need to be added to the test's CMakeList as well.

3. Update solace to handle the new instruction. A regex will need to be made to key off the instruction, and a corresponding function to validate the instruction will need to be made. Look in solace to see how it is done. Once the line syntax is validated, call into the bytgen object to construct the instruction. To queue it up for writing out to file, look to see how other methods do it. Be sure to add the instruction steps to the top of the source file to indicate the stages of completion for the new instruction. 

4. At this point, the new instruction should be parsed, generated, and the byte generation tested. The next piece is to go into /nabla/src/apps/solace/solace_code and write an asm file to showcase the new instructions. Run this through solace to ensure that the syntax checking is correct. 

5. Now that the instructions are generated, it is time to add the instructions into the VM. In /nabla/src/libc/vm/vm.c there is a massive switch/case statement that is used to determine what instruction was fetched. Add a case statement for that instruction. Do whatever that instruction is suppose to do there. Check the other cases to see how to extract information from the instruction. 

6. Check the execution based on the asm / binary generated earlier with the new instructions to make sure that the VM is handling the instruction. The current tests will ensure you didn't break anything (hopefully).

7. More tests. Go into /nabla/src/apps/nabla/tests and add a functionality test for the new instruction. These are a bit more complex than the previous tests. Take a look at existing tests to see how to write it. The goal is to spawn a vm for every possible iteration of the new instruction, step the vm manually, and ensure that everything that the instruction is suppose to achieve is achieved. This test is crucial to ensuring that additions / changes to the VM later down the line don't break existing functionality in some weird edge case that isn't caught until months later and everything falls apart like a house of cards. Make sure that every single valid and invalid permutation of the instruction is tested. 

8. Run the tests. Re-run the tests. Make sure nothing existing is broken, and make sure that no errors are in the instruction. 

