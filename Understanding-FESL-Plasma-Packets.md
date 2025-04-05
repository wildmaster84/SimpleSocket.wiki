# Understanding FESL/Plasma Packet Structure

This document provides a detailed explanation of the structure and contents of an FESL/Plasma packet, specifically focusing on the "NuXBL360Login" request.

## Overview

An FESL/Plasma packet is composed of a header and a body. The header contains metadata about the packet, while the body contains key-value pairs that convey the actual data being transmitted.

### Packet Structure

#### 1. Header
The header is 12 bytes long and is composed of the following fields:

- **Type of Packet (4 bytes)**: Specifies the type of packet. For example, "acct" for an account packet.
- **Packet Type (1 byte)**: Indicates the type of packet. Possible values are:
  - `00`: Ping packet
  - `80`: Single packet response
  - `b0`: Multi-packet response
  - `c0`: Single packet request
  - `f0`: Multi-packet request
- **Transaction ID (3 bytes)**: A unique identifier for the transaction. This ID must match the corresponding response packet.
- **Size of Packet (4 bytes)**: Size/length indicator is a 4-byte integer, It indicates the size of the entire packet (header + body).

#### 2. Body
The body contains key-value pairs separated by newline characters (`\x09`). Each key-value pair ends with a newline character, and the body ends with a null byte (`\x00`).

### Example Packet

Here is an example hex stream for a "NuXBL360Login" request:
```plaintext
61636374c00000020000007954584e3d4e7558424c3336304c6f67696e0a787569643d2d323330353834303237383833373033333336310a67616d65727461673d77696c646d617374657238340a6d6163416464723d243030323234383335326530360a636f6e736f6c6549643d3031323334353637380a00
```

#### Header Breakdown
```plaintext
61 63 63 74 c0 00 00 02 00 00 00 79
```

- **Type of Packet**: `61 63 63 74` (acct)
- **Packet Type**: `c0` (single packet request)
- **Transaction ID**: `00 00 02`
- **Size of Packet**: `00 00 00 79` (121 bytes)

#### Body Breakdown
```plaintext
54584e3d4e7558424c3336304c6f67696e0a787569643d2d323330353834303237383833373033333336310a67616d65727461673d77696c646d617374657238340a6d6163416464723d243030323234383335326530360a636f6e736f6c6549643d3031323334353637380a00
```

Converting the body from hex to ASCII:
```plaintext
TXN=NuXBL360Login
xuid=-2305840278837033361
gamertag=wildmaster84
macAddr=$002248352e06
consoleId=012345678
```

### Full Example Packet

```plaintext
Header:
  Type of Packet: accL
  Packet Type: c0 (single packet request)
  Ticket ID: 00 00 02
  Size of Packet: 121 bytes

Body:
  TXN=NuXBL360Login
  xuid=-2305840278837033361
  gamertag=wildmaster84
  macAddr=$002248352e06
  consoleId=012345678
```

- **Type of request**: `TXN`
- **Xbox User Id**: `xuid`
- **Players Display name**: `gamertag`
- **Device Mac Address**: `macAddr`
- **Console ID**: `consoleId` (Xenia does not use this)

### Additional Notes
- The body of the packet always contains the "TXN" key, which specifies the type of transaction being requested.
- Each key-value pair in the body ends with a newline character (\x0A).
- The entire packet ends with a null byte (\x00).
- When responding to a request packet, the first thing you should check is if the packet is too large. If so, then you should use `b0` or `f0` depending on the packet so be sure to respond accordingly.