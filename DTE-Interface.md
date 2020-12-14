# DTE-Interface for connecting the LOGO! PC cable

Rev. Bb

December 2020

## Compact RS232 to TTL Converter with Male DB9 and Grove Connector

The Mini RS232 Seriel TTL Converter from China is a compact UART to RS232 Converter Module for out connection the Arduino to the _LOGO!_ PG Cable.

I have create my own version, because I was not sure if the standard RS232 DB9 connectors are supports RTS (which is bridged to power the electronics in the PC cable). The product is not compatible to the [5-wire](https://en.wikipedia.org/wiki/RS-232#3-wire_and_5-wire_RS-232) RS232 standard. 

![alt text][RS232converter]
>Figure _RS232 Converter_ connected to the Arduino

### Specs.
- Convert TTL (Transistor-Transistor Logic) level signals to __RS-232__ interface
- D-SUB 9pin (RS232) __MALE__ connector
- Supports 3V to 5.5V power supply (we must use 5V for our project)
- IC: MAX3232
- Pitch: 2.54mm 
- RTS pin: connected to VCC

### PIN Layout

Grove Pin | Name      | Signal        | Color
--------- | --------- | ------------- | ------
4         | GND       | Ground        | black
3         | VCC       | Voltage 5V    | red
2         | &uarr; TX | Transmit Data | white 
1         | &darr; RX | Receive Data  | yellow

__Note:__ 1) DB9 Pin 6 have to be bridged to VCC to power the electronics in the PC cable. The system connected with the LOGO! cable must be able to supply at least 5 mA current through this Pin of its RS232 interface.

![alt text][PinAssignmentDB9]
>Figure _PIN Layout_ of the Mini RS232 Seriel TTL Converter Board

![alt text][PinAssignment]
>Figure _PIN Layout_ incl. the Grove connector

### Usefull links
- [Mini RS232 to TTL Converter Module Board](https://www.google.com/search?q=mini+rs232+to+ttl+converter "Google search")

[RS232converter]: https://github.com/brickpool/logo/blob/master/extras/images/RS232_to_TTL_converter.jpg "RS232 to TTL Converter"

[PinAssignmentDB9]: https://github.com/brickpool/logo/blob/master/extras/images/Pin_Assignment_DB9.jpg "Pin Assignment"

[PinAssignment]: https://github.com/brickpool/logo/blob/master/extras/images/Pin_Assignment.jpg "Pin Assignment"
