# Welcome to the CCS-Mk2 Wiki!

Hi! I'm your first Markdown file in **StackEdit**. If you want to learn about StackEdit, you can read me. If you want to play with Markdown, you can edit me. Once you have finished with me, you can create new files by opening the **file explorer** on the left corner of the navigation bar.


# Markdown extensions

StackEdit extends the standard Markdown syntax by adding extra **Markdown extensions**, providing you with some nice features.

> **ProTip:** You can disable any **Markdown extension** in the **File properties** dialog.


## Truffle - CCS Communication Protocol

Truffle is the protocol used in all communication between hardware in CCS.
> N.B. Truffle is only the working name, tbc.

|                |Value				 |Description                  |
|----------------|-------------------------------|-----------------------------|
|Start		 |`#`             		 |Start of the payload.        |
|Header		 |`<DAT:LP:CC>`            	 |Type of payload, sender of the payload, and the intended recipient, each seperated by a single colon. Must be two characters in length. Enclosed by < >.|
|Data|`TEMPERATURE@22:LOAD@50:PRESSURE@450`|Main content of the payload, label and data seperated by single @ (at sign). Each label-data pair seperated by single : (colon).        |
|End		 |`#`				 |End of the payload.


Example payload:	`#<DAT:LP:CC>TEMP:22~LOAD:50~PRESSURE:450#`