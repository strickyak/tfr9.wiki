The TFR/905 is a "single board computer"designed for the Hitachi HD63C09EP microprocessor (or CPU).
The current revision of the board is the TFR/905h, as of May 2025.

Often just called the "6309" for short, this CPU was lauched in 1982 as a "second source" for the Motorola 6809 CPU.
[The 6309 Wikipedia page](https://en.wikipedia.org/wiki/Hitachi_6309) tells more about this CPU
and the story of how its extra registers, opcodes, and other features were revealed,
and has links to other references. Because it is so compatible with the Motorola 6809E,
[the 6809 Wikipedia page](https://en.wikipedia.org/wiki/Motorola_6809) also has applicable stories and insights,
and sometimes we casually use the term 6809 to refer to either chip. 

For the purpose of this hardware design, the important aspects of this CPU are

*   The "C" means the CPU can be clocked at up to 3.5 MHz (and perhaps faster).

*  The "E" means the clock is external to the CPU, which gives us more control.

*  The "P" means it is a Plastic DIP (Dual Inline Package), fitting ordinary through-hole 40-pin
DIP sockets often used for CPUs of the 1970s and 1980s. 

*  The 6309 uses CMOS technology, unlike the NMOS technology used in the Motorola 6809. 
CMOS is somewhat important to us, but a 6809E might be able to work, too.
The CMOS chip draws less power and can be clocked more slowly when that is desired.
It has different electrical characteristics on its inputs and outputs,
but is generally compatible with any typical TTL or CMOS chips (at 5V or 3.3V).


