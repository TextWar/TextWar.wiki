# TextWarProtocol

TextWar client and server interact through the TextWar protocol, which is an application protocol similar to the HTTP protocol.

NOTICE: One Socket is one client for TextWar Protocol

This is the structure.

```
[TextWar]\r\n
Time-Stamp:  xxx\r\n
Data-Length: xxx\r\n\r\n
{data json base64}
```
The client needs to verify that the timestamp in the packet is bigger than the timestamp of the previous packet, and the Data-Length matches the length of the data json (after base64 encoding).

NOTICE: But it is worth noting that each client sends a request, not a reconnection