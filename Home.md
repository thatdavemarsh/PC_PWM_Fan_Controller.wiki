# Welcome to the PC_PWM_Fan_Controller wiki!

Have a really old PC that you just can't resist water cooling for no go reason?  Discover that your CPU PWM fan header doesn't have a custom pump curve like modern UEFI board controller interfaces?

Well, you came to the right place.  This project takes an Arduino Nano and connects it between your PC fan header and your downstream pump or fan.

I used this as a development project for understanding of the AT328 micro and how its interrupts work.  I learned a lot about the low level of the chip which I love.  The project works and I'm working on mounting it to a PCB from JCLPCB.

[EasyEDA Project Link to Schematic and PCB Layout](https://oshwlab.com/marshy459/pc-pump-controller)

[Update 20210213]

I finally got around to building and testing the board.  Wouldn't you know it, I did what I wondered if I had done...I mixed up the input and output signal traces.  I've updated the project files to fix this and my running board has some jumpers on the back.  Please with how it came out.

Next up I'll design a mounting bezel for a remote LCD display for the front of my case. 