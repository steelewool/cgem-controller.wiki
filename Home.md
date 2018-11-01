Welcome to the cgem-controller wiki!

I'm starting with some general notes to start with.

I installed cutecom on my Raspberry Pi which worked for communicating with the hand controller and allowed me to resolve several issues. Cutecom also worked from my Linux on my work laptop but I had to prefix the command with 'sudo'.

The link: [AstroQuery](https://astroquery.readthedocs.io/en/latest/index.html) provides info on how to use the astroquery package.

How to use the simulator: [How to use the Cgem Simulator](https://github.com/steelewool/cgem-controller/wiki/Simulator)

Debugging the serial interface: [Debugging with socat](https://github.com/steelewool/cgem-controller/wiki/Debugging-With-socat)

The python debugger (pdb) and be kicked off as:

sudo python -m pdb cgemObserveMessierObjects.py

Note the sudo isn't part of running the dubugger - but the keyboard module I'm using requires root privileges to run.

