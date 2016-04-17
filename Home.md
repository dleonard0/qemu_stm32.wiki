# About

This is a fork of beckus/qemu_stm32 with the idea of using a web browser to interact with the emulated target.

I have some custom hardware I want to emulate: LEDs, switches, analogue signals and GPIO stuff. I plan to write the peripheral simulation in javascript/html (svg/canvas?) and have these connected to a QEMU instance over websockets.

The idea is I mock up what the hardware looks like in a web page: that page connects to QEMU's QMP control/query channel. Immediately, it can query the emulator state, and a button can reset the emulator all with qmp messages.

## So far

* added [[proto=http|websocket chardevs]] to QEMU's chardev. This is intended to be attached to a QMP handler, but it could also be used as a general purpose character stream
* added [[qemu_wire|Virtual wires in QEMU]] support for ADC, GPIOs and external 'drivers'
* implemented a simple demo to [[talk QMP from javascript|QMP execution from Javascript]].

## To-do

* add general purpose IRQ/wire attachments to qapi.json
* extend the demo to
** represent a blinking LED in a web page
** supply a pushbutton on the web page linked to PA0 (the pushbutton on the P103 board)
** supply a small terminal console for the RS232 port (UART2)