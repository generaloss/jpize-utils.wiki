# TCPConnection

Абстрактный класс [TCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPConnection.java) содержит следующие методы:

``` java
SocketChannel channel()
Socket socket()
SelectionKey selectionKey()

// отправка массива байтов разными способами
boolean send(byte[] bytes)
boolean send(DataStreamWriter streamWriter)
boolean send(NetPacket<?> packet)

boolean isConnected()
boolean isClosed()

// установка криптографа для получения или отправки данных
void encodeOutput(Cipher encryptCipher)
void encodeInput(Cipher decryptCipher)
void encode(Cipher encryptCipher, Cipher decryptCipher)
void encode(AESKey encodeKey)

// прикрипление пользовательского объекта
void attach(Object attachment)
<O> O attachment()

int getPort()
int getLocalPort()
InetAddress getAddress()
InetAddress getLocalAddress()

void close()
// и некоторые другие..
```

Реализации:

| Класс                                                                                                                                  | TCPConnectionType | Описание                                                   |
|----------------------------------------------------------------------------------------------------------------------------------------|-------------------|------------------------------------------------------------|
| [NativeTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/NativeTCPConnection.java) | NATIVE            | Реализует стандартный механизм отправки и получения данных |
| [PacketTCPConnection](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/PacketTCPConnection.java) | PACKET            | Гарантированно читает весь массив отправленных байтов      | 

По умолчанию установлен тип подключения PACKET.

---
# TCPListener

[TCPListener](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListener.java):
``` java
void receive(TCPConnection sender, byte[] bytes)
```
Служит для обработки полученных данных.

[TCPListenerStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPListenerStream.java):
``` java
void receive(TCPConnection sender, ExtDataInputStream stream)
```
Предоставляет [ExtDataInputStream](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/io/ExtDataInputStream.java) вместо массива для более удобного считывания данных.

---
# TCPClient

Класс [TCPClient](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPClient.java) содержит следующие методы:

``` java
TCPConnection connection()

// измененный тип подключения применится при следующем вызове метода connect()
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

Класс [TCPServer](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/tcp/TCPServer.java) содержит следующие методы:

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

// отправить данные всем подключениям
boolean broadcast(byte[] bytes)
boolean broadcast(DataStreamWriter streamWriter)
boolean broadcast(NetPacket<?> packet)
boolean broadcast(TCPConnection except, byte[] bytes)
boolean broadcast(TCPConnection except, DataStreamWriter streamWriter)
boolean broadcast(TCPConnection except, NetPacket<?> packet)
```