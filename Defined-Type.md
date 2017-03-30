## WebSocketFrameType

| Type                                    | Value | Meaning  |
| --------------------------------------- |:---------:| -----:|
| ERROR_FRAME                | 0xFF00      | Something wrong when get/make data frame    |
| INCOMPLETE_FRAME                | 0xFE00      | Actual data length is too short    |
| OPENING_FRAME                | 0x3300      | Opening handshake    |
| CLOSING_FRAME                | 0x3400      | Closing notification    |
| DONE_TEXT                | 0x01      | Last part of a text data    |
| DONE_TEXT_BEHIND                | 0x02      | Last part of a text data but there are more data frames are appended behind this data    |
| DONE_BINARY                | 0x03      | Last part of a binary data    |
| DONE_BINARY_BEHIND                | 0x04      | Last part of a binary data but there are more data frames are appended behind this data    |
| CONTIN_TEXT | 0x05 | Middle part or first part of a text data, and more data are coming|
| CONTIN_TEXT_BEHIND| 0x06| Middle part or first part of a text data, and more data are coming, and more data appended behind this data|
| CONTIN_BINARY | 0x07 | Middle part or first part of a binary data, and more data are coming|
| CONTIN_BINARY_BEHIND | 0x08 | Middle part or first part of a binary data, and more data are coming, and more data appended behind this data|
| OVERSIZE_FRAME | 0x09 | Data is too large to fit into buffer|
| NO_MESSAGE | 0x0A| No data can be received|
| RECYCLE_THREAD | 0x0B | Notify program to recycle a thread|
| TEXT_FRAME | 0x81| Text data|
| BINARY_FRAME | 0x82| Binary data|
| PING_FRAME | 0x19| Ping data frame|
| PONG_FRAME | 0x1A| Pong data frame|