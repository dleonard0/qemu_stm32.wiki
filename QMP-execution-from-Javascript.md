This page builds on [[websocket chardevs]], where it was shown how QEMU can run a simple web server and serve websocket connections. Here we show Javascript in the browser can invoke QMP commands over the websocket, and receive asynchronous events, too.

# class QMP

The file webroot/qmp.js contains a class that, given a websocket connected to a QEMU process, implements the QEMU Machine Protocol (QMP) over it. The two main features are _command execution_ and _event routing_.

    class QMP {
        constructor(uri) { ... }
        execute(commandname, arguments) { ... }
        close(code, reason) { ... }
        addEventListener(qmp_type, listener) { ... }
        removeEventListsner(qmp_type, listener) { ... }
    }

The available QMP command names are documented in the file _qmp-commands.txt_ in the QEMU source tree. For example, let's execute the command _query-status_:

    var qmp = new QMP("ws://localhost:8000/");
    qmp.execute("query-status").then(function(result) {
        console.log("the result was", result);
    })

# `QMP.execute`

The `QMP.execute()` function returns a Promise to execute the command as soon as it is able. A normal reply from QEMU will resolve the promise, and call the _then_ branch. Errors returned from QEMU will reject the promise. Calling `QMP.close()` before the execution reply is received, or any other unexpected connection loss will also reject the execution promise.

The _arguments_ argument to `QMP.execute()` is an object used to fill in the `arguments` part of the QMP request, while the first argument is used for the `execute` part. Please see the QMP documentation for detail, but the following example is illustrative. For example, in Javascript you may invoke:

    qmp.execute("test", [1,2,3,4])

and the QMP class will transmit the following JSON message into the QMP channel:

    { "execute": "test", "arguments": [1, 2, 3, 4], "id": "1001" }

(ID numbers are automatically managed; `QMP.execute()` will handle out-of-order replies.)

# Errors and rejection

When an execution error is received from QEMU, the promise is _rejected_ with an `Error` object containing the error description. Fields of the `e` object passed to the rejection function are:
* `e.name` - the error name as sent by QEMU

The description part of the error contains the `desc` part of the message.

TBD: This is not very satisfying and probably needs to be fixed up.

# QMP Events

If you are expecting QMP events, you should register a listener with `QMP.addEventListener`. The event messages received over the websocket will be converted to Javascript-style Event objects and dispatched to listeners. For example, if QEMU sends this unsolicited JSON message:

    { "event": "SHUTDOWN", "timestamp": {"seconds": 123, "microseconds": 456 } }

then a listener function previously added for event type `"SHUTDOWN"` will be called. The listener will be called with an `Event`-class object with the following fields:
* `type` = `"SHUTDOWN"`
* `timestamp` = `123.00456`
* `data` = `undefined`    (because there was no `"data":...` portion of the example event)

# QMP.capabilities

After connection, a QMP instance receives a capabilities object. I don't know what it's for, but its stored in the instance if you need it.