# Overview

To use the package concept, it is important to understand how they work.

A **packet** is a class that inherits
[NetPacket\<H\>](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacket.java),
where `H` is the class for handling the packet.

When a packet is created or registered with [NetPacketDispatcher](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacketDispatcher.java),
a unique ID is generated
based on the packet class name (class location is ignored), 
so each packet name must be different.

Process of transmitting a packet:
1. When sending, the packet ID is written and the write() method is called to write all the necessary packet data.
2. After the data is received by the other side, the packet ID is read.
3. [NetPacketDispatcher](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacketDispatcher.java)
finds the class of the registered packet and creates a packet object.
4. In this object, the read() method is called for the remaining data and the handle() method is called for further processing.



---
# Packet Handler

In this example, the client will send a packet with a message to the server, 
so the packet will need to be processed on the server side.

Let's create a class to handle the packet:

``` java
public class ServerPacketHandler {
    
    public void handleMessagePacket(MessagePacket2S packet) {
        // print in console message from the received packet
        System.out.println(packet.getMessage());
    }
    
}
```
* This class must contain methods for all packets in whose classes it is specified as an `H` handler.
* The method must have an argument to pass a specific packet object, such as `(MessagePacket packet)`.
* The same package handler can be used simultaneously on both server and client.

> [!TIP]
> On the server side, handlers can be created individually
> for each connection in `TCPServer.setOnConnect(() -> {...})` and attached using the
> `TCPConnection.attach(handler)` method.



---
# Packet


Let's create a `MessagePacket2S` packet with a text message 
(`2S` in this case means 'to server'):

``` java
public class MessagePacket2S extends NetPacket<ServerPacketHandler> {

    private String message;

    public MessagePacket2S(String message) { // constructor with data to transmitting
        this.message = message;
    }
    
    public MessagePacket2S() { } // empty constructor
    
    public String getMessage() {
        return message;
    }
    
    @Override
    public void write(ExtDataOutputStream stream) throws IOException {
        // write data for sending
        stream.writeUTFString(message);
    }

    @Override
    public void read(ExtDataInputStream stream) throws IOException {
        // read received data
        message = stream.readUTFString();
    }

    @Override
    public void handle(ServerPacketHandler handler) { // handle this packet
        // pass the packet to the handler
        handler.handleMessagePacket(this);
    }
}
```

> [!IMPORTANT]
> The packet class must contain an empty constructor so that it can be correctly recreated when received.



---
# NetPacketDispatcher

The package manager needs to be created on the receiving side (in our case on the server side) 
and register all the packet classes that will be received:

``` java
NetPacketDispatcher packetDispatcher = new NetPacketDispatcher();
packetDispatcher.register(MessagePacket2S.class);
```

To read the packet data, you need to call
`readPacket(byte[] bytes, Object handler)` like this:
``` java
packetDispatcher.readPacket(bytes, serverPacketHandler);
```

All that remains is to call `handle()` on the read packets (in our case `MessagePacket2S`):
``` java
packetDispatcher.handlePackets();
``` 
> [!TIP]
> It can be called immediately after `readPacket()`
> or elsewhere to avoid unnecessary load on the
> server/client thread with the logic of packet processing methods.
  


---
# Packet Transmission

Server-side code:

``` java
public static void main(String[] args) {
    ServerPacketHandler handler = new ServerPacketHandler();
    
    NetPacketDispatcher packetDispatcher = new NetPacketDispatcher();
    packetDispatcher.register(MessagePacket2S.class);

    TCPServer server = new TCPServer();
    server.setOnReceive((sender, bytes) -> {
        packetDispatcher.readPacket(bytes, handler);
        packetDispatcher.handlePackets();
        // close the server after receiving the packet
        server.close();
    });
    server.run(65000);
    
    // waiting for the server to complete its work
    TimeUtils.waitFor(server::isClosed);
}
```

Client-side code:

``` java
public static void main(String[] args) {
    TCPClient client = new TCPClient();
    client.connect("localhost", 65000);
    // send a packet with a message
    client.send(new MessagePacket2S("Hello, Server!"));
}
```