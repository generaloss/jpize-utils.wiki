## [*Net*](src/main/java/jpize/util/net)

Encrypted TCP connection example:
``` java
// generate key for connection encoding (you can also use any other Cipher)
AESKey key = new AESKey(256); 

// create server
TCPServer server = new TCPServer();
server.setOnReceive((sender, bytes) -> {
    System.out.println("Received: " + new String(bytes)); 
});
server.setOnConnect((connection) -> {
    connection.encode(key); 
});
server.run(65000);

// create client
TCPClient client = new TCPClient();
client.connect("localhost", 65000);
client.encode(key);
client.send("Hello, World!".getBytes());
```

Packets example:
``` java
// create packet handler
MyPacketHandler handler = new MyPacketHandler();
// create packet dispatcher and register packets
NetPacketDispatcher packetDispatcher = new NetPacketDispatcher()
        .register(MsgPacket.class, AnotherPacket.class, ...);

// create server and set receiver
TCPServer server = new TCPServer();
server.setOnReceive((sender, bytes) -> {
    packetDispatcher.readPacket(bytes, handler);
    packetDispatcher.handlePackets(); // invoke handleMessage()
});
server.run(65000);

// create client and send packet
TCPClient client = new TCPClient();
client.connect("localhost", 65000);
client.send(new MsgPacket("My message!"));


// Handler for packets
public static class MyPacketHandler implements INetPacketHandler {
    // create methods for each packet
    public void handleMessagePacket(MsgPacket packet) {
        System.out.println(packet.message);
    }
    public void handleAnotherPacket(AnotherPacket packet) {
        ...
    }
}

// Message Packet
public static class MsgPacket extends NetPacket<MyPacketHandler> { // MyPacketHandler 
    public String message;
    
    public MsgPacket(String message) {
        this.message = message;
    }
    
    public MsgPacket() { } // empty constructor for class instancing before reading

    public void write(ExtDataOutputStream stream) throws IOException { // write data before send
        stream.writeStringUTF(message);
    }
    
    public void read(ExtDataInputStream stream) throws IOException { // read data in same order after receive 
        message = stream.readStringUTF();
    }
    
    public void handle(MyPacketHandler handler) { // handle this packet
        handler.handleMessagePacket(this);
    }
}
```

UDP connection example:
``` java
// open UDP server and listen for datagramm packets
UDPServer listener = new UDPServer(65000, packet -> {
    System.out.println(new String(packet.getData())); // receive "Hello, world!"
});

// connect and send "Hello, world!" bytes
UDPClient connection = new UDPClient("localhost", 65000);
connection.send("Hello, world!".getBytes(), "localhost", 65000);
```