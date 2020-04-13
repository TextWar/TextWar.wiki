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

The TextWar Protocol has two working modes: `splitting mode` or `common mode`

The splittingMode of `server.cfg` determines which working mode the server uses

If you are in common mode:

Use a Socket link, work in two threads, one thread is responsible for writing, and one thread is responsible for reading, and then flow information to the required place according to message and state

example:
```java
        Socket socket = new Socket();
        Protocol protocol = new Protocol();
        socket.connect(new InetSocketAddress("127.0.0.1",8765));
        new Thread(()->{
            while (true) {
                try {
                    TextWarProtocol protocol1 = new TextWarProtocol()
                            .addJSONCode("type", "player")
                            .addJSONCode("action", "login")
                            .addJSONCode("name", "laolu11334")
                            .addJSONCode("password", "12345")
                            .addJSONCode("rad", 5);
                    socket.getOutputStream().write(protocol1.encode());
                    Thread.sleep(1000);
                } catch (Exception e) {
                    e.printStackTrace();
                }

            }
        }).start();
        new Thread(()->{
            while(true){
                try {
                    JSONObject jsonObject = protocol.decode(socket.getInputStream()).getJsonObject();
                    if((Integer)jsonObject.get("state") == 101){
                        System.out.println("heartbeat!!");
                    }else{
                        System.out.println(protocol.decode(socket.getInputStream()).getJsonObject()); 
                    }
                }catch (Exception e){
                    e.printStackTrace();
                }
            }
        }).start();
```

If you are in splitting mode:

TextWar protocol sending and receiving methods
1. Set up two sockets to connect to the server port.
2. The first connected Socket is responsible for sending requests and receiving responses.
3. The second connected Socket is only responsible for receiving the information broadcast by the server.
4. The second connected socket is responsible for receiving ALIVE packets (state is 101) to determine whether the client is connected to the server. After receiving the CLOSE packet, the first connected socket will also receive a CLOSE packet and two After this all must be disconnected.

example:

```java
        Socket socket1 = new Socket();
        Socket socket2 = new Socket();
        Protocol protocol = new Protocol();
        socket1.connect(new InetSocketAddress("127.0.0.1",8765));
        socket2.connect(new InetSocketAddress("127.0.0.1",8765));
//        第一个socket是发request和接受response
        new Thread(()->{
            while (true) {
                try {
                    TextWarProtocol protocol1 = new TextWarProtocol()
                            .addJSONCode("type", "player")
                            .addJSONCode("action", "login")
                            .addJSONCode("name", "laolu11334")
                            .addJSONCode("password", "12345")
                            .addJSONCode("rad", 5);
                    System.out.println("socket1");
                    socket1.getOutputStream().write(protocol1.encode());
                    TextWarProtocol response = protocol.decode(socket1.getInputStream());
                    if ((int) response.getJsonObject().get("state") == Handler.CLOSE) {
                        System.out.println("disconnect");
                        break;
                    } else {
                        System.out.println(response.getJson());
                    }
                    Thread.sleep(100);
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
        Protocol protocol1 = new Protocol();
        
        new Thread(()->{
            while(true){
                try{
                    TextWarProtocol data;
                    System.err.println("socket02");
                    while ((data = protocol1.decode(socket2.getInputStream())) == null);
                    if((int) data.getJsonObject().get("state") == Handler.ALIVE){
                        System.err.println("alive");
                    }else{
                        if ((int) data.getJsonObject().get("state") == Handler.CLOSE) {
                            System.err.println("disconnect");
                            break;
                        } else {
                            System.err.println(data.getJson());
                        }
                    }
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

