On my Raspberry Pi the following line was working to debug the serial communication:

socat -v -D -d -d PTY,link=./pty1,b9600,cfmakeraw GOPEN:/dev/ttyUSB0,b9600,cfmakeraw
