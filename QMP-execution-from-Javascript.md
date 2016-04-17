This page builds on [[websocket chardevs]], where it was shown how QEMU can run a simple web server and serve websocket connections.

# class QMP

The file webroot/qmp.js contains a QMP delegate class that can execute QMP commands, as well as dispatch received QMP events to listeners.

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

The `QMP.execute()` function will return a Promise to execute the command as soon as it can. Errors returned from QEMU will reject the promise. Calling `QMP.close()` before the execution reply is received, or an unexpected connection loss will also reject the execution promise.

The second argument to `QMP.execute()` is used to fill in the `arguments` part of the QMP request, while the first argument is used for the `execute` part. For example, in Javascript you may invoke:

    qmp.execute("test", [1,2,3,4])

and it will send the following JSON message into the QMP channel:

    { "execute": "test", "arguments": [1, 2, 3, 4], "id": "1001" }

ID numbers are automatically managed and `QMP.execute()` will handle out-of-order results.

# Errors and rejection

When an execution error is received from QEMU, the promise is _rejected_ and passed an `Error` object containing the error. Fields of the `e` object passed to the rejection function are:
* `e.name` - the error name as sent by QEMU

The description part of the error contains the `desc` part of the message.

TBD: This is not very satisfying and probably needs to be fixed up.

# QMP Events

If you are expecting QMP events, you should register a listener with `QMP.addEventListener`. The event messages will be converted to Javascript-style Event objects. For example, if QEMU sends this unsolicited JSON message:

    { "event": "SHUTDOWN", "timestamp": {"seconds": 123, "microseconds": 456 } }

then a listener function added for type `"SHUTDOWN"` will be called with an `Event`-class object. The object will have the following fields:
* `type` = `"SHUTDOWN"`
* `timestamp` = `123.00456`
* `data` = `undefined`    (because there was no `"data":...` portion of the example event)

# QMP.capabilities

After connection, a QMP instance receives a capabilities object. I don't know what it's for, but its stored in the instance if you need it.