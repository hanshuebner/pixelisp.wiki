# Game Frame Hardware

The Game Frame is a 16x16 RGB LED display in a wall-mountable housing.
By default, it is controlled by a
[Teensy LC](http://www.pjrc.com/teensy/teensyLC.html), which is a
microcontroller board based on an 8-bit ATMEL CPU and that is
compatible to the popular [Arduino](https://www.arduino.cc/) platform.
By choosing an Arduino compatible board, LEDSEQ got access to a host
of libraries that makes interfacing with the leds and the other
on-board hardware from C++ easy.

## LEDs

The LEDs of the Game Frame are of the APA102 5050 type, which are
described in detail in
[this blog post by Tim](https://cpldcpu.com/2014/08/27/apa102/).  Each
of the LEDs contains a controller IC that implements a serial protocol
which allows chains of LEDs to be controlled using a single serial
data stream.  A synchronous serial protocol with a separate clock line
is used, which is compatible to the
[Raspberry Pi's SPI port](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md).
This port is supported by a driver in Raspbian and needs no special
configuration to drive the LEDs.

## IR receiver

The Game Frame comes with a remote control which is used by the
original controller provide access to an on-screen menu for
configuration.  A standard IR receiver is built into the frame, and
it can be directly attached to any GPIO port of the Raspberry Pi.  The
[lirc](http://www.lirc.org/) package can then be read to decode the IR
signals and make them available to applications.

## Clock

The game frame has an on-board, battery backed up
[DS1307 clock chip](https://www.maximintegrated.com/en/products/digital/real-time-clocks/DS1307.html)
which provides an
[I²C interface](https://en.wikipedia.org/wiki/I%C2%B2C) for host
access.  The clock chip is supported by Raspbian.

## SD-Card slot

The factory content of the Game Frame is stored on a MicroSD card
which is interfaced to the controller using a synchronous serial
interface.  The SD-Card slot is not required for the Raspberry Pi
based Game Frame.
