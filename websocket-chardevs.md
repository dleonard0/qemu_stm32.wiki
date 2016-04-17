This documents a websocket protocol extension to QEMU:

    -chardev socket,proto=http,server,...

# Socket protocols

Previously, sockets had one of two encoding modes: raw or telnet. This was to assist CLI access to a QEMU instances using the `telnet` client. Telnet mode escapes IAC bytes and inserts some early commands to put the channel into 8-bit no-echo mode. It was selected with the boolean option `telnet`, as in `-chardev socket,telnet,...`.

However in order to add two new protocols, `proto=http` and `proto=ws`, the `telnet` option has been deprecated and is equivalent to `proto=telnet`. The old "raw" TCP mode is simply `proto=tcp`.

# HTTP and websockets

Websocket is a bidirectional, binary and UTF-8 friendly protocol with extensible in-band control signalling. It resembles TELNET quite closely in function. However, nobody uses the Websocket protocol directly. Instead, a typical client first establish a HTTP connection, and then request an _upgrade_ to Websocket.

A QEMU chardev with options `proto=http,server` will act as a small web server. It will even serve simple pages from a subdirectory called _webroot_ if it is present. However, its main function is to grant client requests to upgrade their connection to a websocket. After that happens, the chardev will operate as a bidirectional binary transport. The chardev will handle pings and keepalives automatically.

A QEMU chardev <strike>can also</strike> _will be able to_ connect to a remote HTTP server, request an upgrade to websocket protocol and establish a similar bidirectional binary connection.

# Example

The following starts an emulator running that listens for HTTP connections on port 8000.

    arm-softmmu/qemu-system-arm -M stm32-p103 \
       -chardev socket,id=qmp,port=8000,host=*,server,proto=http,wait=off \
       -mon chardev=qmp,mode=control,pretty=on \
       -kernel ../main.bin

A browser pointed at port 8000 would receive the file webroot/index.html. Example javascript in that document could construct a websocket like so:

    <script type="text/javascript">
        window.onload = function(e) {
            var u = new URL(document.baseURI);
            u.protocol = "ws:";
            var ws = new WebSocket(u.href);
            ws.addEventListener('open', function () {
                ws.send(JSON.stringify({
                    execute: "qmp_capabilities"
                }));
            })
        }
    </script>

