There are many different SFP/SFP+ Transceivers out there and hardly any of them follow the standards.

The protocol between the CPU and the SFP Tranceiver is normally I2C.

The Transceiver generally appears on the following device ids 0x50, 0x51 and sometimes also 0x56.

Then there are other protocols that can be transported over the top of I2C.
C22
C45
C45 over C22
ROLLBALL

Then there are also various GPIOs used to detect LOS etc.

Some of the GPIOs that are supposed to be doing LOS, are instead doing UART over those pins.

There is no logical approach to any of this.

One cannot select a register and detect what method the SFP is using. One has to try the various methods and hope they work, except that using method A on a SFP of type B might cause the SFP to fail.

Also, some SFP/SFP+ transceivers lie about what they support. For example, have a 0x56 page, but it turns out to be read only, and so none of C22 or C45 work over it.

This is why SFP and SFP+ transceivers in Linux are a minefield of trial and error for the user until they find one that works in their device.
On top of this SFP/SFP+ transceivers are not necessarily cheap, so once a user had brought one, they normally wish to try and make it work, rather than send it back and get another one.

There is currently no consensus on the best way forward, or even if a way forward exists.
