This page builds on [[websocket chardevs]], where it was shown how QEMU can run a simple web server while it serves websocket connections.

# class QMP

The file webroot/qmp.js contains a QMP delegate class that can construct Promises to execute QMP commands, as well as dispatch received QMP events to listeners.

    class QMP {
        constructor(uri) { ... }
        execute(command, arguments) { ... }
        close(code, reason) { ... }
        addEventListener(qmp_type, listener) { ... }
        removeEventListsner(qmp_type, listener) { ... }
    }

Your webapp can control a QEMU instance using the QMP (QEMU Messaging Protocol). The available QMP commands are documented in the file _qmp-commands.txt_ in the QEMU source tree. For example, let's execute _query-status_:

    var qmp = new QMP("ws://localhost:8000/");
    qmp.execute("query-status").then(function(result) {
        console.log("the result was", result);
    })

# `QMP.execute`

The `QMP.execute` function will return a promise to execute the command as soon as it can. Errors returned from QEMU will reject the promise. Calling `QMP.close` before the execution reply is received will also reject the promise.

The second argument to `QMP.execute` is used to fill in the `arguments` part of the QMP request, while the first argument is used for the `execute` part. For example, in Javascript you may invoke:

    qmp.execute("test", [1,2,3,4])

This will send the following JSON message into the QMP channel

    { "execute": "test", "arguments": [1, 2, 3, 4], "id": "1001" }

# QMP Events

If you are expecting QMP events, you should register a listener with `QMP.addEventListener`. The event messages will be converted to Javascript-style Event objects. For example, if QEMU sends this unsolicited JSON message:

    { "event": "SHUTDOWN", "timestamp": {"seconds": 123, "microseconds": 456 } }

then a listener function added for type `"SHUTDOWN"` will be called with an `Event`-class object. The object will have the following fields:
* `type` = `"SHUTDOWN"`
* `timestamp` = `123.00456`
* `data` = `undefined`    (because there was no `"data":...` portion of the example event)
