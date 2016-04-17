QEMU can emulate some embedded SoCs, but what if you want to emulate simple signal wires, like pushbuttons and LEDs?

I really wanted to attach simple emulated peripherals to STM32's GPIOs and ADCs. For the STM32 these are currently modelled in QEMU as "irq" objects. QEMU irqs are simple: either asserted or not, and with an efficient implementation for edges. I think though that irqs are the wrong model for STM32, whose I/O ports are more like tri-stateable wires. Certainly for DAC/ADC lines, the wires take variable voltages.

Researching this I found another group attempting to make an AT91SAM7X emulator with QEMU. They lamented the absence of a GPIO-controlled LED as a "notoriously missing component" [Navara 2009](https://dip.felk.cvut.cz/browse/pdfcache/navarfil_2009bach.pdf). This appears to be a pain point for people emulating embedded systems.

So,QEMU can do with some a virtual wire model to make microcontroller emulation more useful.

Note that the intent of this is for simple wires. I²C and other bus-like channels are better done as purpose-built devices. My aim is to externalize some simple digital and analogue channels from QEMU as [Extended VCD](http://inst.eecs.berkeley.edu/~cs150/fa06/Labs/verilog-ieee.pdf#page=360) waveforms.

# Design

The design I settled on is based on the Verilog wire model. In this model, a wire is a passive object attached to zero or more wire-drivers. Each wire-driver asserts the _value_ that the wire should take, along with the _strength_ of the assertion. The strongest attached wire-driver determines the actual value the wire.

The two object types in QEMU are available with `#include <hw/wire.h>`:
* `qemu_wire`
* `qemu_wiredriver`

Wires are constructed with `wire = qemu_allocate_wire()`, drivers are constructed with `qemu_allocate_wiredriver()` and attached to wires with `qemu_wire_attach(wire, driver)`. You can drive a logical `true` onto the wire with `qemu_wire_drive(driver, STRENGTH_DEFAULT, true)`. Then the wire's value can sensed with `val = qemu_wire_sense(wire, &strength)`.  Here `val` would be true, and `STRENGTH_DEFAULT` would be stored in the (optional) `strength` variable.

The strength level constants are defined per Verilog:

|   | `#define` |
|---|---|
| 0 | `STRENGTH_HI_Z` |
| 1 | `STRENGTH_SMALL` |
| 2 | `STRENGTH_MEDIUM` |
| 3 | `STRENGTH_WEAK` |
| 4 | `STRENGTH_LARGE` |
| 5 | `STRENGTH_PULL`  |
| 6 | `STRENGTH_STRONG` |
| 7 | `STRENGTH_SUPPLY` |

The default strength is 5. A wire driver using strength 0 (Hi-Z) is effectively disabled.

## Listeners

A virtual wire model is of not much use if it cannot trigger something when it changes. So, you can attach listeners:

    typedef void (*qemu_wire_handler)(void *opaque, qemu_wire wire);
    void qemu_wire_listen(qemu_wire wire, qemu_wire_handler handler, void *opaque);
    void qemu_wire_unlisten(qemu_wire wire, qemu_wire_handler handler, void *opaque)

Listen-trigger loops are detected and an error message is displayed.

## Digital and analogue values

Wires should model both digital and analogue values. I settled on a union of `int + bool` as the set of values that a wire can take, or that a driver can drive. The `int` part is for analogue values, and the `bool` part is for digital.

    void qemu_wire_drive(qemu_wiredriver driver, unsigned strength, bool dval);
    void qemu_wire_drive_a(qemu_wiredriver driver, unsigned strength, int aval);
    
    bool qemu_wire_sense(qemu_wire wire, unsigned *strength_return);
    int  qemu_wire_sense_a(qemu_wire wire, unsigned *strength_return);

Internally, a wire knows what "mode" its value is in (analogue or digital), so if the "wrong" sense function is used, it must translate its value to the other mode. Here are the translation rules:

* Wires are constructed with an analogue threshold value called _v_<sub>intrinsic</sub>
* If a wire is driven by a digital value and sensed as analogue, then it senses
    * as `0` if the drive value is `false`, or 
    * as _v_<sub>intrinsic</sub> if the drive value is `true`
* If a wire is driven by an analogue value _v_<sub>drive</sub> and sensed as digital, then it senses
    * as `false` if _v_<sub>drive</sub>&nbsp;&lt;&nbsp;&frac12;_v_<sub>intrinsic</sub>, or
    * as `true` if _v_<sub>drive</sub>&nbsp;&ge;&nbsp;&frac12;_v_<sub>intrinsic</sub>

Currently, _v_<sub>intrinsic</sub>&nbsp;=&nbsp;33000000 &mu;V.

Disabling a wire-driver is achieved by driving any value with a Hi-Z strength. A convenience function helps:

    void qemu_wire_drive_z(qemu_wiredriver driver);

## Integration with qemu_irq

Some convenience functions are provided to have an IRQ drive a wire, or vice-versa.

    qemu_irq qemu_wire_driver_irq(qemu_wiredriver driver, int n);
    void qemu_wire_listen_irq(qemu_wire wire, const qemu_irq *irqp);
    void qemu_wire_unlisten_irq(qemu_wire wire, const qemu_irq *irqp);

If you have a wire you are sensing, and need it driven by an interrupt source, use `qemu_wire_driver_irq()`. Conversely, if you need to provide an interrupt source from a wire that something else is driving, use `qemu_wire_listen_irq()`.

## Conflicts

Conflicts arise when two wire-drivers assert a wire with different values _of the same strength_. This design does not define what value is sensed, but it does allow detection of a conflicted wire.

    bool qemu_wire_sense_conflicted(qemu_wire wire);

## Multi wires: Coherent wires and buses

If you have a group of wire-drivers it can make sense to change their outputs all at once, so that there is no unnecessary re-invocation of listeners. 

    void qemu_wire_multi_drive(const struct qemu_wire_drive *drives, unsigned n);

Similarly, you can sense a group of wires together if you want their digital bits packed as an integer:

    uint32_t qemu_wire_multi_sense(const qemu_wire *wires, unsigned n,
                                   unsigned *weakest_strength_return);

Finally, there is second form of listener that will be called only when the effective value of a wire group changes:

    void *qemu_wire_multi_listen(const qemu_wire *wires, unsigned n,
                                 qemu_wire_multi_handler multi_handler,
                                 void *opaque);
    typedef void (*qemu_wire_multi_handler)(void *opaque, uint32_t value,
                                            unsigned weakest_strength,
                                            unsigned n, const qemu_wire *wires);

## VCD waveforms

So perhaps the most useful kind of output from QEMU for wires would be a VCD waveform. TBD
