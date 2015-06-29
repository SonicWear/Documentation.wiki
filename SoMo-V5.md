SoMo V5 and above have the following Arduino pinout:

* D1: POWER LED - This controls the **green** power LED.  Remember to explicitly turn this ON in your sketch!  This can also be toggled for a diagnostic.
* D8: TX to the XBee - this is used by the SoftwareSerial Library (see above) to transmit data.
* D4: RX from the XBee - this is used by the SoftwareSerial Library (see above) to receive data.
* D10: DIO0 on the XBee (note that D10 is shared with the 4-pin header pinout)
* D0:  DIO2 on the XBee
* D11: DIO4 on the XBee
* D5:  DIO11 on the XBee
* D13: DIO12 on the XBee
* D9: Header I/O #1
* D10: Header I/O #2  (shared with DIO0 on Arduino)

The header pinout from bottom to top is as follows: 

* GND (square hole)
* D9
* D10
* Vcc = regulated 3.3V
