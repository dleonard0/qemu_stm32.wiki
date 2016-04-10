# About

This is a fork of beckus/qemu_stm32 with the idea of using a browser to allow interaction with of the emulated target.

I have some custom hardware I want to emulate, LEDs, switches, analogue signals and GPIO stuff. I plan to write the peripheral simulation in javascript/html (svg/canvas?) and have these connected to a QEMU instance over websockets.

## So far

*  added proto=http to QEMU's chardev. This is intended to be attached to a QMP handler, but it could also be used as a general purpose character stream

## To-do

* add general purpose IRQ attachments to qapi.json
* extend the demo to
** represent a blinking LED in a web page
** supply a pushbutton on the web page linked to PA0 (the pushbutton on the P103 board)
** supply a small terminal console for the RS232 port (UART2)