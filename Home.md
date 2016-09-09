#Welcome to the BTPrint wiki!

## BTPrint
BTPrint is a mini-library for Windows CE/Mobile to help developers print using mobile printers.

Unlike dektop printing, mobile printing does not employ a driver. Users need to send specific print commands - e.g. Print Line, Print Barcode etc. - to Bluetooth Port of paired device. The following block is a an example of CPCL set of command to print _Hello World_:

    ! 0 200 200 400 1
    LABEL
    CONTRAST 0
    TONE 0
    SPEED 3
    PAGE-WIDTH 400
    GAP-SENSE 130
    PREFEED 0
    POSTFEED 0
    PRESENT-AT 0 2
    CHAR-SET7 WINDOWS-1254
    T 0 6 33 169 Hello World
    FORM
    PRINT

Same example with XPML set of commands:

    <xpml><page quantity='0' pitch='50.8 mm'></xpml>SIZE 50.8 mm, 50.8 mm
    DIRECTION 0,0
    REFERENCE 0,0
    OFFSET 0 mm
    SET PEEL OFF
    SET CUTTER OFF
    SET PARTIAL_CUTTER OFF
    <xpml></page></xpml><xpml><page quantity='1' pitch='50.8 mm'></xpml>SET TEAR ON
    CLS
    CODEPAGE 1254
    TEXT 335,237,"0",180,19,18,"Hello World"
    PRINT 1,1
    <xpml></page></xpml><xpml><end/></xpml>

Printing is done by sending these commands to printer. A developer simply can store these commands in an string and send these to printer using `sp.Write(COMMAND_SET_TO_SEND);` method of `SerialPort` class. 

_Note: Mobile printers supports certain emulations e.g ESC/POS, CPCL, ZPL etc._