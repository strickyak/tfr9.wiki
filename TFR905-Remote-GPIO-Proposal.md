The TFR/905 uses GPIO pins 0 to 11 internally for clocking the 6309 and multiplexing signals to and from it.

That leaves the following for experimentaion: eleven pins 12 to 22, and three pins 26 to 28. 
There's also the LED output on pin 25 (assuming you aren't using a "W" version of the Pi Pico).

The first eight free pins 12 to 19 can be used for High Speed Transmit,
like emitting video signals, so we'll consider them one group.
Let's call them Port X.

The other group will just contain 6 pins, 20 to 22 and 26 to 28.
Let's call them Port Y (since the Y chromosome in humans is shorter).

## Simple GPIO

The 6309 port addresses can be changed, but here's a starting proposal.

| 6309 Address | Name | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | Comment |
|--------------|------|----|----|----|----|----|----|----|----|---------|
| $FF0C        | X Data | G19 | G18 | G17 | G16 | G15 | G14 | G13 | G12 | Read pin values.  Write pin values, for outputs. |
| $FF0D        | Y Data |   - |   - | G28 | G27 | G26 | G22 | G21 | G20 | (same) |





