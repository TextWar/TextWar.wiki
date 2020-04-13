# TextWarProtocol

TextWar client and server interact through the TextWar protocol, which is an application protocol similar to the HTTP protocol.

This is the structure.

```
[TextWar]\r\n
Time-Stamp:  xxx\r\n
Data-Length: xxx\r\n\r\n
{data json base64}
```
The client needs to verify that the timestamp in the packet is bigger than the timestamp of the previous packet, and the Data-Length matches the length of the data json (after base64 encoding).

TextWar protocol sending and receiving methods
1. Set up two sockets to connect to the server port.
2. The first connected Socket is responsible for sending requests and receiving responses.
3. The second connected Socket is only responsible for receiving the information broadcast by the server.
4. The second connected socket is responsible for receiving ALIVE packets (state is 101) to determine whether the client is connected to the server. After receiving the CLOSE packet, the first connected socket will also receive a CLOSE packet and two After this all must be disconnected.

code:

```java
Socket socket1 = new Socket();
        Socket socket2 = new Socket();
        Protocol protocol = new Protocol();
        socket1.connect(new InetSocketAddress("127.0.0.1",8765));
        socket2.connect(new InetSocketAddress("127.0.0.1",8765));
        //第一个socket是发request和接受response
        new Thread(()->{
            while (true) {
                try {
                    TextWarProtocol protocol1 = new TextWarProtocol()
                            .addJSONCode("type", "player")
                            .addJSONCode("action", "login")
                            .addJSONCode("name", "laolu11334")
                            .addJSONCode("password", "12345")
                            .addJSONCode("rad", 5);
                    socket1.getOutputStream().write(protocol1.encode());
                    TextWarProtocol response = protocol.decode(socket1.getInputStream());
                    if (response.getJsonObject().get("state") != null && (int) response.getJsonObject().get("state") == Handler.CLOSE) {
                        System.out.println("disconnect");
                        break;
                    } else {
                        System.out.println(response.getJson());
                    }
                    Thread.sleep(500);
                } catch (Exception e) {
                    e.printStackTrace();
                    break;

                }
            }
            try {
                socket1.close();
            }catch (Exception e1){
                e1.printStackTrace();
            }
        }).start();
        //第二个socket是接受服务端的数据包
        new Thread(()->{
            while(true){
                try{
                    TextWarProtocol data;
                    while ((data = protocol.decode(socket2.getInputStream())) == null);
                    if((int) data.getJsonObject().get("state") == Handler.ALIVE){
                        System.out.println("alive");
                    }else{
                        if ((int) data.getJsonObject().get("state") == Handler.CLOSE) {
                            System.out.println("disconnect");
                            break;
                        } else {
                            System.out.println(data.getJson());
                        }
                    }
                    Thread.sleep(500);
                }catch (Exception e){
                    e.printStackTrace();
                    break;

                }
            }
            try {
                socket2.close();
            }catch (Exception e1){
                e1.printStackTrace();
            }
        }).start();
```

