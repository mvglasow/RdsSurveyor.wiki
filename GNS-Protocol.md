The GNS protocol is a proprietary protocol used by TMC receivers manufactured by GNS. These devices come bundled with many brands of sat-nav devices and are available with different connections. (Note that some devices, despite having USB connectors, are not actually USB devices but need a converter to communicate via USB. How to connect such a device is beyond the scope of this article.)

No public specification of the protocol is known, but some attempts at reverse-engineering have been made. All information here is reverse-engineered, may be inaccurate and come without any warranty. Although no cases of devices being bricked by sending random commands to them are known, there is no guarantee. Use this information at your own risk.

# Hardware

Although advertised as TMC receivers, these devices are actually full RDS receivers, which can be used to pick up anything that is transmitted as part of the RDS data stream. This goes for TMC but also other data—some stations broadcast things such as pager data or GPS correction (RASANT), all of which could in theory picked up with these dongles and the appropriate decoder software.

Most devices communicate over a serial connection. Parameters mostly seem to be: 38400 bps, 8 data bits, no parity, 1 stop bit, no flow control/handshake (the latter is important if the device is accessed via a UART connection, which does not support hardware flow control).

## Devices

Devices tested so far include:
* 9830 TMC
* TrafficBox FM9

# Protocol

The GNS protocol is a binary protocol. Several versions appear to exist, of which 2.0 and 3.0 are known.

The 9830 TMC appears to implement version 2.0, while the TrafficBox FM9 appears to implement version 3.0.

Newer devices appear to be backward compatible with older protocol versions, allowing them to work with older software. The opposite may not be true and depends primarily on the software, not on the device.

Commands have a fixed length of 5 bytes and begin with 0xFF, followed by the command, two bytes of parameters and a repetition of the command.

Responses have a fixed length of 10 bytes and begin and end with 0x3F ("?"). Two kinds of responses are possible:
* RDS groups: The 8-byte payload contains one RDS group (8 bytes). No information on block errors seems to be transmitted. These are sent unsolicited when a station is received which transmits RDS data.
* Status responses: These *mostly* begin with two null bytes after the initial 0x3F, followed by the command code. Since the first two bytes correspond to the PI code in a RDS group (for which 0000 is illegal, although occasionally seen on some cable networks), this can be used to distinguish status responses from RDS groups. The only known exception to this rule is the response to the manufacturer identification command.

## Enable

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x56`                          |
| Command  | `FF 56 78 78 56`                |
| Response | `3F 00 00 56 aa bb cc dd ee 3F` |

Parameters for the command always seem to be `78 78`.

`aa`–`ee` of the response seem to carry device/protocol information.

Responses observed so far:
* `3F 00 00 56 06 06 30 09 01 3F` (9830 TMC)
* `3F 00 00 56 05 13 2D 05 05 3F` (FM9)
* `3F 00 00 56 05 2B 2E 0B 05 3F` (FM9, EAN 4037735101845, ca. 2006)

## Disable

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x53`                          |
| Command  | `FF 53 78 78 53`                |
| Response | none                            |

Parameters for the command always seem to be `78 78`.

## Tune to frequency

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x73` (FM9), `0x46` (9830)     |
| Command  | `FF 73 aa bb 73`                |
| Response | `3F 00 00 .. aa bb cc 00 00 3F` |

`aa` in both the request and response is the channel number. Channels are 100 MHz wide and start at 87.5 MHz (note that this is the same scheme used in RDS). `0xCD` (108.0 MHz) seems to be the upper boundary. `0x00` in theory means 87.5 MHz but is also used for “OFF” (note that in RDS, `0x00` is not a valid channel number).

`bb` in the request does not seem to carry any important information, `0x05` and  `0x78` have been observed.

`bb cc` in the response indicates whether RDS was received—`01 55` indicates RDS, `00 00` indicates no RDS reception.

## Scan

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x59` (FM9), `0x79` (9830)     |
| Command  | `FF 59 aa bb 59`                |
| Response | `3F 00 00 .. 00 6F 6B 00 00 3F` |

`aa` is the start frequency (same as for tuning).

`bb`: `0x01` to scan upwards, `0x00` to scan downwards

`6F 6B` is `ok`.

## Scanned frequency

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x66`                          |
| Command  | none                            |
| Response | `3F 00 00 66 aa bb cc 00 00 3F` |

This response is sent unsolicited while a scan is in progress.

Response parameters are the same as in the tuning response.

## Manufacturer information

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x43`                          |
| Command  | `FF 43 aa bb 43`                |
| Response | `3F 47 4E 53 20 47 6D 62 48 3F` |

`aa` does not seem to canny any important information, `0x00` to `0x0F` have been observed.

`bb` always seems to be `0x00`.

`47 4E 53 20 47 6D 62 48` is `GNS GmbH`.

## Error

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x00`                          |
| Command  | none                            |
| Response | `3F 00 00 00 45 72 72 00 00 3F` |

Appears to be sent when an error is detected (invalid command/parameters?)

`45 72 72` is `Err`.

## Authentication?

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x41` (FM9 only)               |
| Command  | `FF 41 aa bb 41`                |
| Response | `3F 00 00 41 aa bb cc dd 00 3F` |

This opcode has only been observed with the FM9. It appears to be a kind of challenge/response authentication for the application to verify that it is talking to an authentic GNS dongle and not a clone or recorded data. This has been corroborated by intercepting communication between an application and the FM9: the application would reject the dongle unless the correct response was provided. Nothing is currently known about the algorithm, or whether it depends solely upon the challenge or possibly upon other parameters. For the purpose of getting data from the dongle, it is not required, as the dongle will talk to any application.

`aa` and `bb` in the command appear to be the challenge. Permissible value for either byte are `0x00` to `0xFE`. `0xFF` is not allowed for either byte.

`aa`–`dd` may be the response bytes; however, sending the same command (with the same challenge) twice will produce different results.

Responses observed so far:
* `3F 00 00 41 49 81 FF 4D 00 3F` (FM9, challenge was presumably `FF 41 D7 A3 41`)
* `3F 00 00 41 99 23 6F 34 00 3F` (FM9, same challenge)
* `3F 00 00 41 45 84 2E 07 00 3F` (FM9, same challenge)

# Sources

* http://www.china-rns.com/blogs/zoulou/68-gns-tmc-protocol-partly-disclosed.html
* https://wiki.matthiasbock.net/index.php?title=GNS_TMC_Protocol_%28partly%29_disclosed&oldid=513