# About

This is a fork of beckus/qemu_stm32 with the goal of using a web browser to interact with the emulated target.

I have some custom hardware I want to emulate: LEDs, switches, analogue signals and GPIO stuff. I plan to write the peripheral simulation in javascript/html (svg/canvas?) and have these connected to a QEMU instance over websockets.

The idea is I mock up what the hardware looks like in a web page: that web page connects to QEMU over a QMP control/query channel. Now javascript functions can query the QEMU state and subscribe to things like GPIO changes. A button can fir a javascript callback that asserts an input into the emulator. Also another HTML button could issue a QMP reset command to the emulator.

## So far

* added [[proto=http|websocket chardevs]] to QEMU's chardev. This is intended to be attached to a QMP handler, but it could also be used as a general purpose character stream
* added [[qemu_wire|Virtual wires in QEMU]] support for ADC, GPIOs and external 'drivers'
* implemented a simple demo to [[talk QMP from javascript|QMP execution from Javascript]].

## To-do

* add general purpose IRQ/wire attachments to qapi.json
* extend the demo to
    * represent a blinking LED in a web page
    * supply a pushbutton on the web page linked to PA0 (the pushbutton on the P103 board)
    * supply a small terminal console for the RS232 port (UART2)

## Related work

* http://lists.nongnu.org/archive/html/qemu-devel/2015-06/threads.html#04227 [Qemu-devel] [RFC] generic-gpio-led & stm32-gpio-led
* http://lists.nongnu.org/archive/html/qemu-devel/2016-03/msg01918.html [Qemu-devel] [PATCH v5 00/15] data-driven device registers
* http://lists.nongnu.org/archive/html/qemu-devel/2016-01/msg03340.html STM32F2xx hw/adc
