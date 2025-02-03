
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