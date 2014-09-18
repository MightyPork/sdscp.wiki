**This page gives some insight into the inner workings of the ASM renderer (and the "M_Grande" mutator it uses). It is not important to know, and not very detailed. If you truly want to see what's going on, feel free to inspect the source code.**

*This info is not 100% accurate and may be outdated.*

The ASM renderer (actually, the mutator) uses SDS-C as "assembler", and compiles your source into it.

The whole program is converted into a single block of instructions that is placed in the `main()` SDS-C function. All calls and jumps are implemented using GOTOs, labels and IFs. The generated source contains some comments to give you better insight and help with debugging.

Since SDS-C does not have a program counter and addresses, it has to use numbered labels for both calling functions, and returning from a call.

To make this possible, a "trampoline" vector is generated at the top of the output code. When a call to a function is required, a return label number is pushed on stack, argument registers are assigned and a jump to trampoline is performed. There, based of value in the address register, a target (the function) is foudn and a jump to it is done. When the function ends, it pops the return address and jumps to trampoline again, to be redirected back to the caller. A possible return value is stored in the retrun value register.

Regarding the local variables, there is a tmp variable pool, and the variables are reused as much as possible (because SDS-C has limited number of user variables). At the beginning of a function, all argument registers are copied to tmp variables, and also all local variables are replaced by temporary variables.

If we wanted to strictly follow a stack architecture, those variables and the arguments with return value would live on stack, but due to SDS-C's limited array support, it's faster and easier with temporary variables for everything.

