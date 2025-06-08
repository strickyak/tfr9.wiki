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

## TFR/905 Goals

The 905 was preceeded by the 901 and the 903.
Compared to those and to some other 6809/6309 single board computers,
these were the goals for the 905:

*  Cheap to produce, using the economical options of 2-layer circuit boards, 100mm x 100mm total size.

*  One vintage 6809-compatible CPU, capable of running OS-9 and NitrOS-9 operating systems,
as well as common software for the Radio Shack (Tandy) Color Computers (versions 1, 2, and 3). 

*  One [Raspberry Pi Pico](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)
controlling as much as possible of the vintage CPU's usage in software (or "firmware"),
allowing use of any of the widely available and highly affordable Pi Pico models
pico1 ($4), pico1w ($6), pico2 ($5), or pico2w ($7). 

*  Leave lots of Raspberry Pi Pico GPIO pins free so they can be used for experimentation
with Video, Sound, SPI or I2C or UART devices, or other ideas. 

## TFR/905 Decisions

Ebay has reliable sources for the HD63C09EP at under $3 (plus shipping and taxes) in single quantities.
These parts have all been good an reliable, in our experience.

At the moment we prefer the pico2.  They are now widely available, and the extra speed and storage
and the extra Programmable I/O block are well worth the extra dollar.  Depending on your intended
usage, the pico2w (with wifi) may also be the best choice. 

The Pi Pico is capable of totally managing all the pins of the 6309. 
By that, we mean the Pico can provide the E and Q Clocks,
can act as ROM and RAM, and can act as I/O devices.
It can also control other functions like RESET, HALT, and various interrupts.

There are tradeoffs to be made, when deciding how many Pi Pico pins to use, and how to
wire them up.   Speed was not a primary goal of the design, and we sacrifice
a bit of speed for the goal of having more GPIO pins free.
This led to the 905's approach of multiplexing signals on an 8-bit "G Bus"
to and from the Pico, and the unique way of using a Binary Counter chip
to control that multiplexing.  This technique is the heart of the 905
and will be explained below.







  



