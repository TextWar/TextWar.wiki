TextWarJSON is based on the json data standard transmitted by TextWarProtocol. When the client and server interact, we use these json to modify and query player data.

#### The Send JSON

SendJSON is mainly a request sent by the client to the server, and the server will find the corresponding parsing handler according to the type

```json
{
   type: "handler_type",
   // ...
}

```

#### The Return JSON

ReturnJSON is the response given by the server to the client. 

It consists of state, message, and data.

state mainly contains 404, 500, 200, and 404 indicates that the type does not exist. 
500 indicates that the sending operation is abnormal, such as a login error or an unexpected server error. 200 Indicates that the request was successful, only 200 data is not empty json.

message represents additional information, such as successful login and registration, etc.

data represents additional json objects, such as map json, etc.

```json
{
    state : code,
    message: "xxx",
    data : {json}
}
```

#### The JSON Type

- Player
- Map
- DataPacket
- Mob

### Player

