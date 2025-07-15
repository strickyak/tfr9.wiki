The TFR/905 uses GPIO pins 0 to 11 internally for clocking the 6309 and multiplexing signals to and from it.

That leaves the following for experimentaion: eleven pins 12 to 22, and three pins 26 to 28. 
There's also the LED output on pin 25 (assuming you aren't using a "W" version of the Pi Pico).

The first eight free pins 12 to 19 can be used for High Speed Transmit (on a Pico2),
like emitting video signals, so we'll consider them one group.
Let's call them Port X.

The other group will just contain 6 pins, 20 to 22 and 26 to 28.
Let's call them Port Y (since the Y chromosome in humans is shorter).

Since the LED is always an output, is not in either port X or Y,
but is handled separately. 

Pi Pico pinout diagrams are available here:
https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html

Inside the Pi Pico, each GPIO ports is "owned" by some hardware
component, such as GPIO, PIO, PWM, UART, SPI, I2C. 
We can make the firmware smart enough to automatically
change the ownership to correspond to the last 6309 
port that accessed it, shutting down the old subsystem
and starting a new one. Then we don't have to define
an "ownership" metaprotocol on the 6309.  


The 6309 port addresses can be changed --
they're very flexible in our firmware --
but this document will make a starting proposal.

## Simple Remote LED (the built-in LED on the Pi Pico board). 

Read or write the low bit of 6309 address $FF0B.
Write 0 for LED off and 1 for LED on.

The first time you read or write this port,
the LED will become "owned" by this address,
and will cease its default behavior (which is currently to
show when interrupts are pending). 

If you read from this port before you write to it,
the LED will turn off. 

## Simple Remote GPIO


| 6309 Address | Name | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | Comment |
|--------------|------|----|----|----|----|----|----|----|----|---------|
| $FF0B        | LED output  |   - |   - |   - |   - |   - |   - |   - | LED | Output only. 0=Off. 1=On. |
| $FF0C        | Port X Data | G19 | G18 | G17 | G16 | G15 | G14 | G13 | G12 | Read pin values.  Write pin values, for outputs. |
| $FF0D        | Port Y Data |   - |   - | G28 | G27 | G26 | G22 | G21 | G20 | (same as above) |
| $FF0E        | Port X Direction | G19 | G18 | G17 | G16 | G15 | G14 | G13 | G12 | Write 0 for input, 1 for output. Defaults to input. |
| $FF0F        | Port Y Direction |   - |   - | G28 | G27 | G26 | G22 | G21 | G20 | (same as above) |

**NOTE:** Each time you use port X or port Y, **all GPIO pins** in that
port will become owned by the port, stopping PWM or SPI
or anything else that was using the pin. 

**Q:** Do we need pull-ups?  Should inputs default to pull-up?

**A:** Yes, or else all unused input pins will have to be connected
to a power rail by the user (to avoid the high-current-middle-voltage
problem of CMOS), and that's a pain. 

## Simple Remote PWM stereo audio ouptut (i.e. Orchestra-90)

Write an unsigned byte to $FF7A for GPIO Pin 22 (conventionally, left channel)
or $FF7B for GPIO Pin 28 (conventionally, right channel)
to create a high frequency PWM output whose duty cycle simulates an
analog voltage level when low-pass-filtered down to Audio frequency range.  

TODO: Calculate simplest RC circuit to safely attach cheap headphones.
Google AI Summary: """Cheap headphones typically have low impedance, usually in the range of 16 to 32 ohms, which makes them compatible with most portable devices like smartphones and laptops without requiring external amplifiers. While some budget studio headphones might be in the 32-80 ohm range for versatility, generally, low-impedance headphones are easier to drive, meaning they can reach higher volumes with lower output voltage from your device"""

A more complex circuit is at the bottom of this schematic:
https://datasheets.raspberrypi.com/rp2040/vga-for-pico-w-schematics.pdf

## TODO: Remote Interrupt

Any of the GPIO pins can cause an interrupt in the Pi Pico.
But we probably don't even need to use that, because we already have a 
tight loop that can poll GPIO pins. 

Provide a port to configure some GPIO pin transition
to trigger an IRQ or FIRQ or NMI on the 6309.

## TODO: Remote UART, SPI, and I2C

Suggest these pins for using the Pico's hardware serial protocols,
and define some ports to configure and use them:

| GPIO Pins | Available Hardware serial |
|-----------|---------------------------|
| 12,13     | UART 0 |
| 12,13     | I2C 0 |
| 14,15     | I2C 1 |
| 12-15     | SPI 1 |
| 16-19     | SPI 0 |

## (TODO) High Speed Transmit (HSTX)

Because of the memory and bandwidth requirements,
providing HSTX to the 6309 is probably going too far!

However building a VGA subsystem in the firmware
that displays some portion of the 6309's RAM
as a text or graphics framebuffer -- perhaps
emulating some modes of the VDG+SAM -- 
should be possible, but costs some RAM and CPU
resources in the Pico.  

## 6309 Port Address Summary

Again: The 6309 port addresses can be changed -- they're very flexible in our firmware -- but this document will make a starting proposal.

| Address | Purpose |
|---------|---------|
| $FF00   | TurbOSim Transmit  |
| $FF01   | TurbOSim Receive   |
| $FF02   | TurbOSim Status    |
| $FF03   | TurbOSim Control   |
| $FF0[0123] | PIA0 in a Coco |
| $FF08   | (future) Debug Logging to PC TConsole `_log` file |
| $FF09   | (future) Control commands to PC TConsole (e.g. reboot, reflash) |
| $FF0B   | LED output |
| $FF0C   | GPIO Port X Data |
| $FF0D   | GPIO Port Y Data | 
| $FF0E   | GPIO Port X Direction |
| $FF0F   | GPIO Port Y Direction | 
| $FF1[CDEF] | PIA0 alias used in Coco ROM |
| $FF7A   | Left audio channel analog value (unsigned byte), GPIO Pin 22 |
| $FF7B   | Right audio channel analog value (unsigned byte), GPIO Pin 28 |
| $FF9[012] | GIME emulation (for Level 2 on coco3) |
| $FFA[0-F] | GIME MMU emulation (for Level 2 on coco3) |

Download Tim's Super Helpful "Color Computer Hardware Reference"
from a link at the bottom of this page:
https://tlindner.macmess.org/?page_id=767


