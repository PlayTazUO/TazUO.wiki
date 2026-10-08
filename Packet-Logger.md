# Packet Logging in TazUO

TazUO includes built-in packet logging functionality to capture network traffic between the client and server. This is useful for debugging, development, and understanding the UO networking protocol.

## Enabling Packet Logging

### Command Line Option

Use the `-packetlog` command line argument to enable packet logging:

```bash
TazUO.exe -packetlog
```

### Selective Packet Logging

You can log specific packet IDs by providing a comma-separated list:

```bash
# Log only specific packet IDs (hexadecimal)
TazUO.exe -packetlog 0x1A,0x20,0x77

# Multiple packet IDs without 0x prefix
TazUO.exe -packetlog 1A,20,77

# Mix of formats (both work)
TazUO.exe -packetlog 0x1A,20,0x77
```

## Log File Location

Packet logs are saved to:
```
<TazUO Directory>/Logs/Network/packets.log
```

The log directory is automatically created if it doesn't exist.

## Log Format

### Header Information
Each logged packet includes:
- **Thread**: The managed thread that processed the packet
- **Timestamp**: UTC time when the packet was captured
- **Direction**: Either "Client -> Server" or "Server -> Client"
- **Packet ID**: Hexadecimal packet identifier, plus the resolved handler name for received packets
- **Length**: Total packet size in bytes
- **Processing time**: For received packets, how long its handler took (milliseconds)

### Hex Dump Format
```
Thread: 1
Time (UTC): 14:30:25
Direction: Client -> Server
ID: 02
Length: 7

         0  1  2  3  4  5  6  7   8  9  A  B  C  D  E  F
         -- -- -- -- -- -- -- --  -- -- -- -- -- -- -- --
00000000  02 00 07 00 01 00 00                              .......
```

## Security Features

### Account Credential Protection
- Packets 0x80 (Account Login) and 0x91 (Game Server Login) are automatically filtered
- Shows `[ACCOUNT CREDENTIALS HIDDEN]` instead of packet contents
- Credentials are only logged if explicitly requested: `-packetlog 0x80,0x91`

## Technical Details

### Key Features
- **Selective Logging**: Filter by specific packet IDs
- **Real-time Writing**: Packets are immediately written to disk
- **ASCII Representation**: Shows printable characters alongside hex data
- **Memory Efficient**: Uses stack-allocated buffers for formatting

## Common Use Cases

### Development and Debugging
```bash
# Log all packets
TazUO.exe -packetlog

# Debug movement packets
TazUO.exe -packetlog 0x02,0x22
- Logging all packets can generate large files quickly during active gameplay
- Use selective logging for specific debugging scenarios
- Account credentials are protected by default for security
- Log files persist between sessions and are not automatically rotated