The GNS protocol is a proprietary protocol used by TMC receivers manufactured by GNS. These devices come bundled with many brands of sat-nav devices and are available with different connections. (Note that some devices, despite having USB connectors, are not actually USB devices but need a converter to communicate via USB. How to connect such a device is beyond the scope of this article.)

No public specification of the protocol is known, but some attempts at reverse-engineering have been made. All information here is reverse-engineered, may be inaccurate and comes without any warranty. Although no cases of devices being bricked by sending random commands to them are known, there is no guarantee. Use this information at your own risk.

# Hardware

The FM9 has been reported to use the Philips/NXP TEA5764HN tuner chip and a LPC921F microcontroller. Presumably, other GNS devices use similar/compatible chips.

Although advertised as TMC receivers, these devices are actually full RDS receivers and can be used to pick up the entire RDS data stream. Apart from TMC, these devices could in theory be used to receive radio text, clock time, pager data or GPS correction (RASANT), provided a station within range airs that kind of information—it is just a matter of writing the appropriate decoder software.

Most devices communicate over a serial connection. Parameters mostly seem to be: 38400 bps, 8 data bits, no parity, 1 stop bit, no flow control/handshake (the latter is important if the device is accessed via a UART connection, which does not support hardware flow control).

## Devices

Devices tested so far include:
* 5843
* 9830 TMC
* FM4
* FM9

## Identification

The dongle has two ways in which it identifies itself:

When powering up, the device will send an identification string like this:
```
GNS V46 - 43/05 - K5
G0
```
This is preceded and followed by CRLF (another CRLF separates the lines).

The first two parts of the first line (`GNS V46 - 43/05`) seem to be the firmware version.

Also, the response to the Enable command (see below) seems to transmit largely the same information in binary form.

Responses observed so far:

| Enable response                 | Power-up ID string           | GNS  | Device type                          |
|---------------------------------|------------------------------|------|--------------------------------------|
| `3F 00 00 56 06 06 30 09 01 3F` |                              | 2.0  | 9830 TMC                             |
| `3F 00 00 56 06 07 30 08 03 3F` |                              | 2.0  | GNS 5843 (Bluetooth), ca. 2007       |
| `3F 00 00 56 05 11 2D 07 03 3F` |                              | 2.0? | unknown (pre-2009, probably GNS 2.0) |
| `3F 00 00 56 05 1D 2E 06 05 3F` |                              | 3.0  | FM4, pre-2009                        |
| `3F 00 00 56 05 13 2D 05 05 3F` |                              | 3.0  | FM9                                  |
| `3F 00 00 56 05 2B 2E 0B 05 3F` | `GNS V46 - 43/05 - K5` `G0`  | 3.0  | FM9, EAN 4037735101845, ca. 2006     |
| `3F 00 00 56 06 1F 30 0B 05 3F` | `GNS V48 - 31/06 - 0B5` `G0` | 3.0  | FM9, pre-2011                        |
|                                 | `GNS V52 - 08/07 - OBD` `G0` | 3.0  | FM9, pre-2009*                       |
| `3F 00 00 56 08 29 38 0C 0F 3F` | N/A (presumably GNS V56 41/08 0CF) | 3.0  | FM9BT-Y (Fakra), 2017                |

*Inaccuracy, notably confusion over the letter O and digit 0, is suspected for this particular sample.

Some values in the power-up ID string seem to correspond to bytes in the enable response:

`3F 00 00 56 aa bb cc dd ee 3F` – `GNS Vcc - bb/aa - ddee`

For the V46 firmware, `dd` appears to correspond to the last letter (K is the 11th letter of the alphabet, 0x0B = 11). In V48, this part seems to be displayed in hexadecimal.

The second line (`G0`) seems to have no counterpart in the enable string.

It is currently unknown how to identify the protocol version (or command set) supported by the device from this data.

# Protocol

The GNS protocol is a binary protocol. Several versions appear to exist, of which 2.0 and 3.0 are known. GNS also mentions 3.5 on their website.

The 9830 TMC and 5843 appear to implement version 2.0, while the FM4 and FM9 appear to implement version 3.0.

Newer devices appear to be backward compatible with older protocol versions, allowing them to work with older software. The opposite may not be true and depends primarily on the software, not on the device.

However, the FM9 reports an error when passed 9830 opcodes (tested with Tune and Scan).

Commands have a fixed length of 5 bytes and begin with 0xFF. Some report that starting a command with 0x3F has worked for them as well, though the FM9 will not accept this. On the other hand, omitting the delimiter altogether has worked on the FM9. The delimiter is followed by the opcode, two bytes of parameters and a repetition of the opcode. Opcodes appear to differ between device generations and/or protocol versions. In the following descriptions, `..` is used as a placeholder for the opcode if it differs between devices.

Responses have a fixed length of 10 bytes and begin and end with 0x3F ("?"). Two kinds of responses are possible:
* RDS groups: The 8-byte payload contains one RDS group (8 bytes). These are sent unsolicited when RDS data is received from the tuned station (however, in tests some stations were reported as RDS stations but no data was received from them). These responses contain no information on block errors.
* Status responses: These *mostly* begin with two null bytes after the initial 0x3F. Since the first two bytes correspond to the PI code in a RDS group (for which 0000 is illegal, although occasionally seen on some cable networks), this can be used to distinguish status responses from RDS groups. The next byte is the opcode: for an immediate response to a command, this is the opcode to the command that produced this response; for unsolicited status responses (scan status being the only one currently known) or the error response, a different opcode is used. The only known exception to this rule is the response to the manufacturer identification command, which does not start with `00 00` and does not repeat the opcode.

## Command Overview

These are all the known commands for the 9830 and the FM9. Opcodes listed as “Invalid” for a particular device will be rejected with an error, or the device will not respond at all.

| Opcode | 9830                              | FM9                               |
|--------|-----------------------------------|-----------------------------------|
| 0x41   | Invalid                           | Authentication(?)                 |
| 0x43   | Manufacturer information          | Manufacturer information          |
| 0x46   | Tune                              | Invalid                           |
| 0x4E   | ?                                 | Function unknown                  |
| 0x53   | Disable                           | Disable                           |
| 0x56   | Enable                            | Enable                            |
| 0x58   | ?                                 | Seek down                         |
| 0x59   | ?                                 | Seek up                           |
| 0x66   | Scanned frequency (response only) | Scanned frequency (response only) |
| 0x6C   | ?                                 | Tuned channel, signal strength    |
| 0x73   | ?                                 | Tune                              |
| 0x78   | Seek down                         | Invalid                           |
| 0x79   | Seek up                           | Invalid                           |

## Enable

Enables the device. Some sources report that this command needs to be sent periodically (every 3 seconds) in order for the device to keep delivering messages, but this may be limited to devices which insert TMC information into NMEA messages.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x56`                          |
| Command  | `FF 56 78 78 56`                |
| Response | `3F 00 00 56 aa bb cc dd ee 3F` |

Parameters for the command always seem to be `78 78`.

`aa`–`ee` of the response seem to report the firmware version, see above.

## Disable

Disables the device. This will, among others, stop delivery of RDS data.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x53`                          |
| Command  | `FF 53 78 78 53`                |
| Response | `3F 00 00 53 00 00 00 00 00 00` or none |

Parameters for the command always seem to be `78 78`. Some sources report there is no response, but a regular response has also been observed.

## Tune to frequency

Tunes to a different frequency.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x73` (FM9), `0x46` (9830)     |
| Command  | `FF .. aa bb ..`                |
| Response | `3F 00 00 .. aa bb cc 00 00 3F` |

`aa` in both the request and response is the channel number. Channels are 100 MHz wide and start at 87.5 MHz (note that this is the same scheme used in RDS). `0xCD` (108.0 MHz) seems to be the upper boundary (passing a higher channel number will tune to 108.0 MHz, as evident in the response). `0x00` in theory means 87.5 MHz (and the response implies that the tuner actually tunes to that frequency), but is also reported to be used for “OFF” (note that in RDS, `0x00` is not a valid channel number).

`bb` in the request does not seem to carry any important information. `0x05` and  `0x78` have been observed with commercial software, but the FM9 seems to accept other values as well.

`bb cc` in the response indicates whether RDS was received—`01 55` indicates RDS, `00 00` indicates no RDS reception. `01 00` has also been observed on several occasions: in one case on a known RDS frequency (although reception may have been hampered by a faulty antenna), otherwise on frequencies adjacent to a known frequency (if channel 42 gave `01 55`, channels 41 and 43 would give `01 00`). Whether the channel transmits stereo audio or not does not seem to make a difference.

## Seek up

Scans the frequency band, starting at the specified frequency and moving on to the next higher frequency, until a station is found which emits RDS data. If a boundary of the frequency band is reached, the scan wraps around. There is no limit on how long a scan can run, i.e. the scan can run indefinitely if no suitable station is received. A scan can be stopped by sending the device a tune command.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x59` (FM9), `0x79` (9830)     |
| Command  | `FF .. aa bb ..`                |
| Response | `3F 00 00 .. 00 6F 6B 00 00 3F` |

`aa` is the start frequency (same as for tuning).

`bb`: Appears to be unused (some sources claim it indicates the seek direction, but this has not been confirmed in tests). `0xFF` seems to be an illegal value, no confirmation or error is reported and no scan appears to start).

`6F 6B` is `ok`.

After the immediate response to this command, the device will return scanned frequency responses until it finds a frequency.

## Seek down

Scans the frequency band backwards, behaves like Seek up (see above) otherwise.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x58` (FM9), `0x78` (9830)     |
| Command  | `FF .. aa bb ..`                |
| Response | `3F 00 00 .. 00 6F 6B 00 00 3F` |

Request and response parameters are the same as for Seek up.

## Scanned frequency

Sent by the tuner while a scan is in progress, once for every frequency which possibly carries a station, until the scan stops at a station.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x66`                          |
| Command  | none                            |
| Response | `3F 00 00 66 aa bb cc 00 00 3F` |

Response parameters are the same as in the tuning response (channel and RDS availability).

## Manufacturer information

Requests a manufacturer identification string from the device.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x43`                          |
| Command  | `FF 43 aa bb 43`                |
| Response | `3F 47 4E 53 20 47 6D 62 48 3F` |

`aa` does not seem to canny any important information, `0x00` to `0x0F` have been observed.

`bb` always seems to be `0x00`.

`47 4E 53 20 47 6D 62 48` is `GNS GmbH`.

## Error

Sent when an error is detected. This has been observed in response to invalid opcodes, as well in one instance which may have been an illegal state (querying RSSI during a seek operation).

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x00`                          |
| Command  | none                            |
| Response | `3F 00 00 00 45 72 72 00 00 3F` |

`45 72 72` is `Err`.

## Authentication?

Presumably causes the device to authenticate to the application, FM9 only. The dongle will function normally without going through this sequence, but applications have been reported to reject dongles which failed to authenticate properly. This has possibly implemented by GNS in their SDK to prevent its usage with dongles not produced by GNS.

This opcode has only been observed with the FM9, not with the 9830. It appears to be a kind of challenge/response authentication for the application to verify that it is talking to an authentic GNS dongle and not a clone or recorded data. This has been corroborated by intercepting communication between an application and the FM9: the application would reject the dongle unless the correct response was provided. Nothing is currently known about the algorithm, or whether it depends solely upon the challenge or possibly upon other parameters (parameters supplied to the Enable command have also been implied). The fact that it takes unusually long (about 150 ms) to return a response implies that cryptographic operations may be taking place in the FM9.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x41` (FM9 only)               |
| Command  | `FF 41 aa bb 41`                |
| Response | `3F 00 00 41 aa bb cc dd 00 3F` |

`aa` and `bb` in the command appear to be the challenge. Permissible value for either byte are `0x00` to `0xFE`. `0xFF` is not allowed for either byte. Certain combinations are also rejected; trying all possible pairings of `0x00`, `0x01`, `0x05` and `0x78` accepted only the following: `00 01`, `00 78`, `01 01`, `01 78`, `05 01`, `05 78`, `78 01`, `78 78`.

`aa`–`dd` may be the response bytes; however, sending the same command (with the same challenge) twice will produce different results.

Responses observed so far:
* `3F 00 00 41 49 81 FF 4D 00 3F` (FM9, challenge was presumably `FF 41 D7 A3 41`)
* `3F 00 00 41 99 23 6F 34 00 3F` (FM9, same challenge)
* `3F 00 00 41 45 84 2E 07 00 3F` (FM9, same challenge)

## Unknown (0x4E)

Found by fuzzing the FM9, purpose unknown.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x4E` (FM9), unknown for 9830  |
| Command  | `FF .. aa bb ..`                |
| Response | `3F 00 00 .. aa bb cc dd ee 3F` |

In the fuzz tests, any pairings of `0x00`, `0x01`, `0x05` and `0x78` were accepted as command parameters.

Response parameters were always `00 00 00 00 00`.

## Tuned channel and signal strength

Reports the currently tuned channel and received signal strength.

|          |                                 |
|----------|---------------------------------|
| Opcode   | `0x6C` (FM9), unknown for 9830  |
| Command  | `FF .. aa bb ..`                |
| Response | `3F 00 00 .. 00 00 aa bb 00 3F` |

Command parameters seem to be ignored.

`aa` in the response appears to be signal strength, values up to `0x0F` have been observed so far.

`bb` seems to be the tuned channel.

# Sources

* http://www.china-rns.com/blogs/zoulou/68-gns-tmc-protocol-partly-disclosed.html
* https://wiki.matthiasbock.net/index.php?title=GNS_TMC_Protocol_%28partly%29_disclosed&oldid=513