# Пример

``` java
// создаем сервер и слушаем датаграммы
UDPServer server = new UDPServer(65000, packet -> {
    System.out.println(new String(packet.getData())); // receive "Hello, world!"
});

// создаем клиент и отправляем "Hello, World!"
UDPClient client = new UDPClient("localhost", 65000);
client.send("Hello, World!".getBytes(), "localhost", 65000);
```