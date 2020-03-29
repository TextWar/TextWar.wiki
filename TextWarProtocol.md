# TextWarProtocol

TextWar client and server interact through the TextWar protocol, which is an application protocol similar to the HTTP protocol.

This is the structure.

```
[TextWar]\r\n
Time-Stamp:  xxx\r\n
Data-Length: xxx\r\n\r\n
{data json base64}
```