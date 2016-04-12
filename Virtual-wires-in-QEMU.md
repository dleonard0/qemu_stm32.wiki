I really want to get notifications via QMP about the state of the target's GPOs and drive its GPIs. For the STM32 these are currently modelled in QEMU as "irq" objects. QEMU irqs are simple: either asserted or not, and with an efficient implementation for edges. I think though irqs are the wrong model for stm32, whose I/O ports are more like tri-state wires. And certainly for DAC/ADC lines, variable voltages.

## A plan for Virtual wires

An attempt to make an AT91SAM7X emulator with QEMU lamented the absence of a GPIO-controlled LED as a "notoriously missing component" [Navara 2009](https://dip.felk.cvut.cz/browse/pdfcache/navarfil_2009bach.pdf))

I think QEMU could do with some virtual wire objects so that microcontroller emulation is more useful. I²C and other bus-like channels could be better done as chardevs. Analogue channels could even be externalized as pcm-like streams? 

So perhaps the most useful kind of output from QEMU for wires would be a VCD waveform. To implement this we'd add a state object, lets call it Wires. It would maintains the state of a collection of wires and wire-buses: hold their names and their values. It would also provide an API for boards to add new wires, for signal 'generators' (wire value-setters) to alter a wire's state, and for signal listeners to attach notification-callbacks. A vcd chardev output would listens to the wires and generates a VCD 'stream'.

But now we have two problems: simulation simultaneity, and feedback loops between signal listeners and signal generators. These can be solved at the same time using simulation timestamps (at the expense of making someone responsible for advancing the simulation time). Now the Wires object can detect two competing changes to a wire within the same instant, and it can set the value to 'indeterminate' and refuse to trigger any more listeners for that wire, thus breaking any circular dependency.

[Extended VCD](http://inst.eecs.berkeley.edu/~cs150/fa06/Labs/verilog-ieee.pdf#page=360) allows for 'port' values (digital or analogue) but with strengths (8 strength levels from Hi-Z to supply). I think the Wires object could model that. Mainly because without it you lose Hi-Z.

The final step for emulating wires is allowing something to attach externally-driven inputs to the Wire via a qmp call. An external entity would execute 'wire_driver_attach(iname, wire_name)' to create/reuse an wire input driver; then execute 'wire_driver_set(iname, value[, strength])' to change the driver level. Static wire drivers could also be created by the board to model the existence of weak pull-ups, etc.

Another qmp call could be to register a wire event listener. This would simply be an object that converts wire change events into qapi events.

