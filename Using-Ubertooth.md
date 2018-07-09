Installing Ubertooth
====================

Ubertooth host software and firmware can be easily installed using the instructions from the [Ubertooth Github repository](https://github.com/greatscottgadgets/ubertooth).  You can either use one of the releases or compile the latest and greatest.  It is important to use the same version of the host software and the firmware.

* [Firmware update instructions](https://github.com/greatscottgadgets/ubertooth/wiki/Firmware)
* [Host build instructions](https://github.com/greatscottgadgets/ubertooth/wiki/Building-from-git)

Using Ubertooth with Wireshark
==============================

Using Ubertooth with Wireshark involves two steps:

1. In a terminal, running `ubertooth-btle`, so that the output goes to a named pipe.
2. In Wireshark, capturing the BTLE packets from the named pipe.

* [Wireshark instructions](https://github.com/greatscottgadgets/ubertooth/wiki/Capturing-BLE-in-Wireshark)

For capturing traffic for a specific board, we need to know its GAP advertisement address, e.g. `00:7e:6b:5f:95:30`.  With that, `ubertooth-btle` can be instructed to follow it:
```
   ubertooth-btle -f -t 00:7e:6b:5f:95:30 -c /tmp/pipe
```

Please note that it may take a few attempts in Ubertooth to get actually connected.  If Ubertooth doesn't follow your connection, simply disconnect and connect again.

Useful filters
==============

* Filter out empty keep-alive packets: `btle.data_header.llid != 0x1`
* 