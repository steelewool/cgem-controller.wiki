This is just a place holder for now. But I intend to document how to use the simulator here.

The simulator runs on the same system the test code is executing on, using a virtual null-modem:
> ./nullmodem.sh

The `nullmodem.sh` script opens two virtual terminal ports as local files: _pty1_ and _pty2_.  The simulator code connects to _pty2_ to parse commands; the test code should use _pty1_ instead of the real serial device.