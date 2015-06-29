Welcome to the SonicWear Developer wiki! Here you can find details for programming the SoMo V5 and legacy SoMo V4 boards.

# Getting Started


# Programming SoMo

SoMo is compatible with the Arduino Leonardo.  To program and upload code, the free Arduino IDE[Arduino IDE](https://www.arduino.cc/en/Main/Software) may be used.  The latest version (currently 1.6.5) is recommended.


# Using SoMo with MaxMSP

SoMo is compatible with the [SensorBox](https://cycling74.com/toolbox/sensorbox/) interface protocol from Cycling '74, developers of MaxMSP.


# Recommended Software  (MacOS X)

To make SoMo appear as a MIDI device in MacOS X, the following free tool can be used.  Note that this is **not** required if you are using the SensorBox interface described above.

1. Hairless MIDI to Serial Bridge  [http://projectgus.github.io/hairless-midiserial/](http://projectgus.github.io/hairless-midiserial/) may be used to receive and parse the incoming MIDI data.

_Note_ Set Hairless MIDI to receive on the virtual .usbserial port (not the Arduino Leonardo port) at 57600 baud (default).   Then set the output to your app's MIDI input port.


# Recommended Software (Windows)

To make SoMo appear as a MIDI device in Windows, two free tools can be used.  Note that both are required:

1. loopMIDI ([http://www.tobias-erichsen.de/software/loopmidi.html](http://www.tobias-erichsen.de/software/loopmidi.html)) may be used to create virtual MIDI devices to bridge between applications.  Create a virtual MIDI device called i.e. SoMo.
1. Hairless MIDI to Serial Bridge  [http://projectgus.github.io/hairless-midiserial/](http://projectgus.github.io/hairless-midiserial/) may be used to receive and parse the incoming MIDI data.

_Note_ Set Hairless MIDI to receive on the virtual COM port (not the Arduino Leonardo port) at 57600 baud (default).   Then set the output to the virtual MIDI port created in loopMIDI.