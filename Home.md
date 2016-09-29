#Welcome to the WirelessPrint wiki!

## WirelessPrint
WirelessPrint is a mini .Net Compact Framework library for Windows CE/Mobile platforms to help developers print using mobile (portable) printers.

## Mobile Printing in a nutshell
Mobile printing as it will be referred by this document: The task of printing a document with mobile (portable) printers using either Bluetooth or Wireless communication.

For more details visit [Mobile Printing](https://github.com/raidensan/BTPrint/wiki/Mobile-Printing) page.

## Quick Start

### Print static data

**Bluetooth SPP:**

    // BT SPP Printing
    string filePath = @"Documens/StaticPrintMe.prn";
    using(IWirelessPrinter printer = new BtSppPrinter("COM8"))
    {
        var fileInfo = new FileInfo(filePath);
        printer.Print(fileInfo);
    }

**Wireless TcpIp:**

    // Wireless TcpIp
    string filePath = @"Documens/StaticPrintMe.prn";
    using(IWirelessPrinter printer = new TcpIpPrinter("192.168.0.200", 9100))
    {
        var fileInfo = new FileInfo(filePath);
        printer.Print(fileInfo);
    }

### Print parameterized data

**Sample parameterized (e.g. `@message`) file containing CPCL commands**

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
    T 0 6 33 169 @message
    FORM
    PRINT

**Bluetooth SPP:**

    // BT SPP Printing
    string filePath = @"Documens/ParameterizedPrintMe.prn";
    using(IWirelessPrinter printer = new BtSppPrinter("COM8"))
    {
        var fileInfo = new FileInfo(filePath);
        // Create new parameters
        IContentParameters params = new ContentParameters();
        // Provide value for parameter
        params.Add("@message", "Hello World");
        printer.Print(fileInfo, Encoding.Unicode, params);
    }

**Wireless TcpIp:**

    // Wireless TcpIp
    string filePath = @"Documens/ParameterizedPrintMe.prn";
    using(IWirelessPrinter printer = new TcpIpPrinter("192.168.0.200", 9100))
    {
        var fileInfo = new FileInfo(filePath);
        // Create new parameters
        IContentParameters params = new ContentParameters();
        // Provide value for parameter
        params.Add("@message", "Hello World");
        printer.Print(fileInfo, Encoding.Unicode, params);
    }