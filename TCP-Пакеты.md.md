# Обзор

Для использования концепции пакетов, важно понимать как они работают.

**Пакет** представляет собой класс, наследующий 
[NetPacket\<H\>](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacket.java),
где `Н` - класс для обработки пакета.

При создании пакета или регистрации в [NetPacketDispatcher](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacketDispatcher.java), 
генерируется уникальный ID 
ориентируясь на название класса пакета (расположение класса игнорируется), 
поэтому название каждого пакета должно отличаться.

Процесс передачи пакета:
1. При отправке записывается ID пакета и вызывается метод write() для записи всех необходимых данных пакета.
2. После принятия данных другой стороной, считывается ID пакета.
3. [NetPacketDispatcher](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/net/packet/NetPacketDispatcher.java)
находит класс зарегистрированного пакета и создает объект пакета.
4. В этом объекте вызывается метод read() для оставшихся данных и метод handle() для последующей обработки.



---
# Обработчик пакетов

В этом примере клиент будет отсылать пакет с сообщением серверу,
поэтому пакет нужно будет обработать на стороне сервера.

Создадим класс для обработки пакета:

``` java
public class ServerPacketHandler {
    
    public void handleMessagePacket(MessagePacket2S packet) {
        // вывод в консоль сообщения из полученного пакета
        System.out.println(packet.getMessage());
    }
    
}
```
* Этот класс должен содержать методы для всех тех пакетов, в классах которых он указан как обработчик `H`.
* В методе должен быть аргумент для передачи объекта конкретного пакета, например `(MessagePacket packet)`.
* Один и тот же обработчик пакетов можно использовать одновременно и на сервере и на клиенте.

> [!TIP]
> На стороне сервера обработчики можно создавать индивидуально 
> для каждого соединения в `TCPServer.setOnConnect(() -> {...})` и прикреплять с помощью метода 
> `TCPConnection.attach(handler)`.



---
# Пакет

Создадим пакет `MessagePacket2S` с текстовым сообщением 
(`2S` в данном случае обозначает 'to server'):

``` java
public class MessagePacket2S extends NetPacket<ServerPacketHandler> {

    private String message;

    public MessagePacket2S(String message) { // конструктор с данными для передачи
        this.message = message;
    }
    
    public MessagePacket2S() { } // пустой конструктор
    
    public String getMessage() {
        return message;
    }
    
    @Override
    public void write(ExtDataOutputStream stream) throws IOException {
        // записываем данные для отправки
        stream.writeUTFString(message);
    }

    @Override
    public void read(ExtDataInputStream stream) throws IOException {
        // читаем полученные данные
        message = stream.readUTFString();
    }

    @Override
    public void handle(ServerPacketHandler handler) { // handle this packet
        // передаем пакет в обработчик
        handler.handleMessagePacket(this);
    }
}
```

> [!IMPORTANT]
> Класс пакета должен содержать пустой конструктор для его корректного воссоздания при получении.



---
# NetPacketDispatcher

Диспетчер пакетов нужно создать на получающей стороне (в нашем случае на серверной)
и зарегистрировать все классы пакетов которые будут приходить:

``` java
NetPacketDispatcher packetDispatcher = new NetPacketDispatcher();
packetDispatcher.register(MessagePacket2S.class);
```

Чтобы прочитать данные пакета нужно вызвать 
`readPacket(byte[] bytes, Object handler)` подобным образом:
``` java
packetDispatcher.readPacket(bytes, serverPacketHandler);
```

Остается вызвать `handle()` у прочитанных пакетов (в нашем случае `MessagePacket2S`):
``` java
packetDispatcher.handlePackets();
``` 
> [!TIP]
> Его можно вызывать сразу после `readPacket()`
> либо в другом месте, чтобы избежать лишней нагрузки на
> серверный/клиентский поток логикой методов обработки пакетов.



---
# Передача Пакета

Код на стороне сервера:

``` java
public static void main(String[] args) {
    ServerPacketHandler handler = new ServerPacketHandler();
    
    NetPacketDispatcher packetDispatcher = new NetPacketDispatcher();
    packetDispatcher.register(MessagePacket2S.class);

    TCPServer server = new TCPServer();
    server.setOnReceive((sender, bytes) -> {
        packetDispatcher.readPacket(bytes, handler);
        packetDispatcher.handlePackets();
        // Закрываем свервер после получения пакета
        server.close();
    });
    server.run(65000);
    
    // Ждем завершения работы свервера
    TimeUtils.waitFor(server::isClosed);
}
```

Код на стороне клиента:

``` java
public static void main(String[] args) {
    TCPClient client = new TCPClient();
    client.connect("localhost", 65000);
    // Отсылаем пакет с сообщением
    client.send(new MessagePacket2S("Hello, Server!"));
}
```