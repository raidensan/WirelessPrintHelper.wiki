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
    string filePath = @"Documens/PrintMe.prn";
    using(IWirelessPrinter printer = new BtSppPrinter("COM8"))
    {
        var fileInfo = new FileInfo(filePath);
        printer.Print(fileInfo);
    }

**Wireless TcpIp:**

    // Wireless TcpIp
    string filePath = @"Documens/PrintMe.prn";
    using(IWirelessPrinter printer = new TcpIpPrinter("192.168.0.200", 9100))
    {
        var fileInfo = new FileInfo(filePath);
        printer.Print(fileInfo);
    }



