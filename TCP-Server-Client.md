# TCPConnection

The abstract class [TCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPConnection.java) contains following methods:

``` java
SocketChannel channel()
Socket socket()
SelectionKey selectionKey()

// sending byte array in different ways
boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)

boolean isConnected()
boolean isClosed()

// set cipher for receiving or sending data
void encodeOutput(Cipher encryptCipher)
void encodeInput(Cipher decryptCipher)
void encode(Cipher encryptCipher, Cipher decryptCipher)
void encode(AESKey encodeKey)

// user object attachment
void attach(Object attachment)
<O> O attachment()

int getPort()
int getLocalPort()
InetAddress getAddress()
InetAddress getLocalAddress()

void close()
// and some others..
```

Implementations:

| Class                                                                                                                                  | TCPConnectionType | Description                                              |
|----------------------------------------------------------------------------------------------------------------------------------------|-------------------|----------------------------------------------------------|
| [NativeTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/NativeTCPConnection.java) | NATIVE            | Implements standard data sending and receiving mechanism |
| [PacketTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/PacketTCPConnection.java) | PACKET            | Guaranteed to read all the array of sent bytes           | 

PACKET connection type is set by default.

---
# TCPListener

[TCPListener](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListener.java):
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Used to process received data.

[TCPListenerStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListenerStream.java):
``` java
void receive(TCPConnection sender, ExtDataInputStream stream)
```
Provides [ExtDataInputStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/io/ExtDataInputStream.java) instead of byte array for more convenient data reading.

---
# TCPClient

The [TCPClient](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPClient.java) class contains following methods:

``` java
TCPConnection connection()

// the changed connection type will be applied when the next connect() method is called
TCPClient setConnectionType(Class<?> tcpConnectionClass)
TCPClient setConnectionType(TCPConnectionType type)

TCPClient setOnConnect(Consumer<TCPConnection> onConnect)
TCPClient setOnDisconnect(Consumer<TCPConnection> onDisconnect)
TCPClient setOnReceive(TCPListener onReceive)
TCPClient setOnReceiveStream(TCPListenerStream onReceive)

TCPClient connect(SocketAddress socketAddress)
TCPClient connect(String host, int port)

boolean isConnected()
boolean isClosed()

TCPClient disconnect()

TCPClient encodeOutput(Cipher encryptCipher)
TCPClient encodeInput(Cipher decryptCipher)
TCPClient encode(Cipher encryptCipher, Cipher decryptCipher)
TCPClient encode(AESKey encodeKey)

boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)
```



---
# TCPServer

The [TCPServer](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPServer.java) class contains following methods:

``` java
TCPServer setConnectionType(Class<?> tcpConnectionClass)
TCPServer setConnectionType(TCPConnectionType type)

TCPServer setOnConnect(Consumer<TCPConnection> onConnect)
TCPServer setOnDisconnect(Consumer<TCPConnection> onDisconnect)
TCPServer setOnReceive(TCPListener onReceive)
TCPServer setOnReceiveStream(TCPListenerStream onReceive)

TCPServer run(SocketAddress address)
TCPServer run(String host, int port)
TCPServer run(int port)

Collection<TCPConnection> getConnections()

boolean isRunning()
boolean isClosed()

TCPServer close()

// send to all connections
boolean broadcast(byte[] bytes)
boolean broadcast(DataStreamWriter streamWriter)
boolean broadcast(NetPacket<?> packet)
boolean broadcast(TCPConnection except, byte[] bytes)
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter)
boolean broadcast(TCPConnection except, NetPacket<?> packet)
```