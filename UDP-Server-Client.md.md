# Example

``` java
// create the server and listen for datagramms
UDPServer server = new UDPServer(65000, packet -> {
    System.out.println(new String(packet.getData())); // receive "Hello, world!"
});

// create the client and send "Hello, World!"
UDPClient client = new UDPClient("localhost", 65000);
client.send("Hello, World!".getBytes(), "localhost", 65000);
```