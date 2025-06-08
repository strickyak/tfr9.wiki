The TFR/905 is a "single board computer" designed for the Hitachi HD63C09EP microprocessor (or CPU).
The current revision of the board is the TFR/905h, as of May 2025.

Often just called the "6309" for short, this CPU was lauched in 1982 as a "second source" for the Motorola 6809 CPU.
[The 6309 Wikipedia page](https://en.wikipedia.org/wiki/Hitachi_6309) tells more about this CPU
and the story of how its extra registers, opcodes, and other features were revealed,
and has links to other references. Because it is so compatible with the Motorola 6809E,
[the 6809 Wikipedia page](https://en.wikipedia.org/wiki/Motorola_6809) also has applicable stories and insights,
and sometimes we casually use the term 6809 to refer to either chip. 

For the purpose of this hardware design, the important aspects of this `HD63C09EP` CPU are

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
Your author has used [this one](https://www.ebay.com/itm/375885991013) in particular.
These parts have all been good and reliable.

At the moment we prefer the pico2.  They are now widely available, and the extra speed and storage
and the extra Programmable I/O block are well worth the extra dollar.  Depending on your intended
usage, the pico2w (with wifi) may also be the best choice. 
The Picos have also all been good and reliable.

The Pi Pico is capable of totally managing all the pins of the 6309. 
By that, we mean the Pico can provide the E and Q Clocks,
can act as ROM and RAM, and can act as I/O devices.
It can also control other functions like RESET, HALT, and various interrupts.

There are tradeoffs to be made, when deciding how many Pi Pico pins to use, and how to
wire them up.   Speed is not a primary goal of the design, and so we sacrifice
a bit of speed for the goal of having more GPIO pins free.
This led to the 905's approach of multiplexing signals on an 8-bit bus (we call the "G Bus")
to and from the Pico, and the unique way of using a Binary Counter chip
to control that multiplexing.  This technique is the heart of the 905 design
and will be explained below.

## Pico GPIO Pins

The 905 uses only 12 of the 26 available GPIO pins on the four
official types of Pi Picos (pico1, pico1w, pico2, pico2w). 
They are used in 3 different groups:

* The G Bus.  GPIO pins 0 to 7 are a bi-directional bus.
Many different signals are multiplexed onto this bus.

* The two clock signals E (GPIO 8) and Q (GPIO 9).   These are outputs from
the Pico and become inputs to the 6309 CPU.  
See 
[The Motorola 6809E Data Sheet](https://colorcomputerarchive.com/repo/Documents/Microprocessors/MC6809/Motorola%20MC6809E%20HMOS%208%20Bit%20Microprocessor%20Datasheet.pdf) 
for details on these clock signals.

* Two more outputs control the Binary Counter that controls the 905's
multiplexing of the G Bus:  The Counter Reset Strobe (GPIO 10) and the
Counter Increment Strobe (GPIO 11). 

Summary:

| GPIO Pin | Function on the TFR/905 |
|----------|-------------------------|
| 0 to 7   | The 8 signals of the G Bus |
| 8        | E Clock |
| 9        | Q Clock |
| 10       | Counter Reset |
| 11       | Counter Increment |
| 12 to 22 | available for other uses |
| 25       | LED (on pico1 and pico2, but not 1w or 2w) |
| 26 to 28 | avaiable for other uses |

## Multiplexing the G Bus based on the Binary Counter State

The TFR/905 uses a 74HC161D "Nexperia Rising Edge Counter"
to control multiplexing.  That chip is actually a 4-bit counter
(counts 0 to 15), but we use it as a 3-bit counter (counts 0 to 7),
and of those eight states we only use the first six (counts 0 to 5, inclusive). 

Two signals from the Pico, the Counter Reset Strobe (GPIO pin 10)
and the Counter Increment Strobe (GPIO pin 11) control the counter.
By toggling the Reset Strobe, you can reset the counter to state 0.
By toggling the Increment Strobe, you can increment the counter state
to the next whole number (0 to 1, 1 to 2, etc).

The Reset Strobe is "active low", so we output a High state on this
pin most of the time, but when we want to reset the counter,
we change it to a Low state for a few nanoseconds and then
back High again.  The counter resets as soon as it sees the Low input.

The Increment Strobe is "rising edge" triggered, so we output a High state
on this pin most of the time, but when we want to increment the
counter, we change it to a Low state for a few nanoseconds and then
back High again.   The counter increments right after the signal
rises back High.  (TODO: would our computer run faster if we keep it low most
of the time, and use a High strobe to increment?)

This table shows the purpose of those six states.

| Counter State | Multiplexing action |
|---------------|---------------------|
| 0 | The CPU's Address bus A0 to A7 drives the G Bus |
| 1 | The CPU's Address bus A8 to A15 drives the G Bus |
| 2 | The CPU's status outputs (R/W et al) drive the G Bus |
| 3 | The CPU's Data bus D0 to D7 drives the G Bus |
| 4 | The G Bus drives the CPU's Data bus D0 to D7 |
| 5 | The G Bus is latched, controlling the CPU's RESET, HALT, IRQ, et al |

This table shows the exact pin assignments in those six states.

| Counter State | Direction | GPIO 0 | GPIO 1 | GPIO 2 | GPIO 3 | GPIO 4 | GPIO 5 | GPIO 6 | GPIO 7 |
|---------------|-----------|--------|--------|--------|--------|--------|--------|--------|--------|
| 0 | < | A0 | A1 | A2 | A3 | A4 | A5 | A6 | A7 |
| 1 | < | A8 | A9 | A10 | A11 | A12 | A13 | A14 | A15 |
| 2 | < | R/W | AVMA | LIC | BA | BS | BUSY | x | x |
| 3 | < | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
| 4 | > | D0 | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
| 5 | L> | RESET | HALT | IRQ | FIRQ | NMI | x | x | x |
| 6 | - | x | x | x | x | x | x | x | x |
| 7 | - | x | x | x | x | x | x | x | x |

We have not marked whether signals are active high or low.  For instance,
we have not drawn a bar over RESET, or otherwise marked it as Active Low.
The multiplexing buffers are non-inverting, so these signals will have
the exact same sense as shown in the Motorola 6809E Data Sheet.

Direction `<` means the named CPU signals are CPU outputs, copied to the G Bus, for inputs to the PICO.

Direction `>` means the named CPU signals are CPU inputs, copied from the G Bus, from outputs from the PICO.

Direction `L>` means the signals from the G Bus are latched when state 5 is left, and will persist until the next time
the counter leaves state 5.  We will leave state 5, going to state 0, by using the Counter Reset Strobe. 

The letter `x` means the signal is not connected or used. 
As in input to the Pico, it will appear random.
As an output from the Pico, it is ignored. 

States 6 and 7 do not drive any signals to or from the G Bus.
These states are not currently used, but could be used to
relinquish the G Bus to external hardware. 

Every signal on the 6309E CPU is made available to the Pico
except for TSC (three state control), which is tied to Ground
so it is inactive. You won't need it.

In addition to changing the counter state, the "data direction"
for the Pico's GPIO pins must be set correctly.   Avoid
any situation in which a GPIO signal is driven from two different devices,
to keep your hardware cool and happy.

## The USB Cable

We use the USB micro connector that is built in to the Pi Pico microcontroller boards.
Consult their documentation.  Details about our program to run on the
other end of the USB cable (e.g. tconsole) and the protocols we currently use
are outside of the scope of this Hardware Reference.

How to flash the Pico's firmware is also in the Pico documentation.
You may use Thonny for Micro Python, CMake and GCC for C++, or any other language or programming environment
you can find support for. 

## Powering the board

The board is designed to be powered by the USB cable.

On the Pi Pico, that USB power provides a +5V output on the Pico's pin 40, "VBUS",
which is used everywhere a +5V rail is needed.

The Pi Pico also provides a +3.3V output on pin 36, "3V3",
which is used everywhere a +3.3V rail is needed.

Ground is the same rail (+0V) for everything on the board.

Consult the Pi Pico hardware documentation for more information about
how the Pico generates these voltages.  (For instance,
if you want to power the board without using a powered USB
cable, you can inject a positive voltage on pin 39, "VSYS", 
from a wide range of possible input voltages.  
Do that through an appropriate diode if the board might be USB-powered
a the same time, which seems likely.)

## Adding Header Pins

The board contains holes for header pins beside every pin on the 6309E
and beside every pin on the Pi Pico.  There are also a couple other
smaller sets of holes for header pins.

The most common header pins will fit.  The spacing is the standard
0.1 inch, or 2.54 mm, as used for Arduino and Raspberry Pi headers.
(Get single row, not double row, headers.) 

Don't be afraid to solder some header pins on, if you want to experiment.
Stick the short ends of the headers through the holes and solder underneath.
Only populate as many holes as you want.  You can add more later. 

You can get wires designed to slide over header pins to carry the signals
to a breadboard.  (You can also usually use a wire-wrap tool to make 
firm connections to header pins, as if they were wire-wrap posts.)

Also the four large mounting holes in the four corners are Ground,
as you would expect.  

## Design Files and Schematic Diagrams

* Schematic Page 1: https://github.com/strickyak/tfr9/blob/main/tfr905h/tfr905h-schematic-page1.png

* Schematic Page 2: https://github.com/strickyak/tfr9/blob/main/tfr905h/tfr905h-schematic-page2.png

* PCB Image: https://github.com/strickyak/tfr9/blob/main/tfr905h/tfr905h-pcb.png

* KICAD design files: https://github.com/strickyak/tfr9/tree/main/tfr905h

Also find Gerber files there, and a Bill of Materials `tfr905h-JLC-BOM.csv` 
and a Placement file `tfr905h_cpl_top.csv` (for ordering circuit boards from 
[jlcpcb.com](http://jlcpcb.com/)
 with everything except the Pi Pico and the 6309E assembled for you). 

Assembled and tested TFR/905h cards will eventually available for purchase here:

* https://computerconect.com/collections/coco-hardware 


## References

* [The Motorola 6809E Data Sheet](https://colorcomputerarchive.com/repo/Documents/Microprocessors/MC6809/Motorola%20MC6809E%20HMOS%208%20Bit%20Microprocessor%20Datasheet.pdf) is the authority and applies to the 6309E almost fully. 

* [Raspberry Pi Pico-series Microcontrollers](https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html)

* [Pi Pico Pinout diagram](https://www.raspberrypi.com/documentation/microcontrollers/images/pico-2-r4-pinout.svg)

* [6309/6809 Summary](https://web.archive.org/web/20180329043820/http://www.lomont.org/Software/Misc/CoCo/Lomont_6809.pdf)
(donate to the [Internet Archive](https://archive.org/)!)

## License

All hardware design files and our original software are available under the 
[MIT License](https://github.com/strickyak/tfr9/blob/main/LICENSE).
Software from other sources might be under their own licenses,
so check the directories and files. 

