# About

This is a fork of beckus/qemu_stm32 with the idea of using a web browser to interact with the emulated target.

I have some custom hardware I want to emulate: LEDs, switches, analogue signals and GPIO stuff. I plan to write the peripheral simulation in javascript/html (svg/canvas?) and have these connected to a QEMU instance over websockets.

The idea is I mock up what the hardware looks like in a web page: that page connects to QEMU's QMP control/query channel. Immediately, it can query the emulator state, and a button can reset the emulator all with qmp messages.

## Tri-state virtual wires

I really want to get notifications from QMP about the state of the target's GPOs and drive its GPIs. For the STM32 these are currently modelled in QEMU as "irq" objects. QEMU irqs are simple: either asserted or not, and with an efficient implementation for edges. I think though irqs are the wrong model for stm32, whose I/O ports are more like tri-state wires. And certainly for DAC/ADC lines, variable voltages.

An attempt to make an AT91SAM7X emulator with QEMU lamented the absence of a GPIO-controlled LED as a "notoriously missing component" [Navara 2009](https://dip.felk.cvut.cz/browse/pdfcache/navarfil_2009bach.pdf))

I think QEMU could do with some virtual wire objects so that microcontroller emulation is more useful. I²C and other bus-like channels could be better done as chardevs. Analogue channels could even be externalized as pcm-like streams?

TBD

## So far

*  added proto=http to QEMU's chardev. This is intended to be attached to a QMP handler, but it could also be used as a general purpose character stream

## To-do

* add general purpose IRQ attachments to qapi.json
* extend the demo to
** represent a blinking LED in a web page
** supply a pushbutton on the web page linked to PA0 (the pushbutton on the P103 board)
** supply a small terminal console for the RS232 port (UART2)