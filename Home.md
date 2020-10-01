# Welcome to the CCS-Mk2 Wiki!

Hi! This is the new centralised location for Chimera Control System MkII documentation. It's still in early days, so feel free to contribute and edit!

# Basic Overview

![Control Hardware Overview](https://cdn.lboro.space/dyn/wiki/Control_Hardware_Overview.PNG)


# Truffle - CCS Communication Protocol

Truffle is the protocol used in all communication between hardware in CCS.
> N.B. Truffle is only the working name, tbc.

|                |Value				 |Description                  |
|----------------|-------------------------------|-----------------------------|
|Start		 |`#`             		 |Start of the payload.        |
|Header		 |`<DAT:LP:CC>`            	 |Type of payload, sender of the payload, and the intended recipient, each seperated by a single colon. Must be two characters in length. Enclosed by < >.|
|Data|`TEMPERATURE@22:LOAD@50:PRESSURE@450`|Main content of the payload, label and data seperated by single @ (at sign). Each label-data pair seperated by single : (colon).        |
|End		 |`#`				 |End of the payload.


Example payload:	`#<DAT:LP:CC>TEMP:22~LOAD:50~PRESSURE:450#`

> Currently only the data transfer packet has been designed, it will eventually support handshakes and command packets.