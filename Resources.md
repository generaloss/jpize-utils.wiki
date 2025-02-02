


---
# Resource

Класс [*Resource*](src/main/java/jpize/util/res/Resource.java) организует общий метод доступа к различным ресурсам:
* [*FileResource*](src/main/java/jpize/util/res/FileResource.java) - файлы и папки
* [*TempFileResource*](src/main/java/jpize/util/res/TempFileResource.java) - временные файлы
* [*InternalResource*](src/main/java/jpize/util/res/InternalResource.java) - внутренние ресурсы исполняемого файла (в проекте обычно находятся в папке 'resources')
* [*URLResource*](src/main/java/jpize/util/res/URLResource.java) - удаленные (облачные) ресурсы
* [*ZipResource*](src/main/java/jpize/util/res/ZipResource.java) - файлы и папки zip архива

Содержит следующие методы:

``` java
boolean exists()

String path()

String name()
String simpleName()
String extension()

InputStream inStream()
ExtDataInputStream inStreamExt()
FastReader reader()

byte[] readBytes()
ByteBuffer readByteBuffer()
String readString(Charset charset)
String readString()
StringList readLines(Charset charset)
StringList readLines()

boolean isFileRes()
boolean isTempRes()
boolean isInternalRes()
boolean isUrlRes()
boolean isZipRes()

FileResource asFileRes()
FileResource asTempRes()
InternalResource asInternalRes()
URLResource asUrlRes()
ZipResource asZipRes()

String toString()
```



---
# FileResource

Класс [*FileResource*](src/main/java/jpize/util/res/FileResource.java) расширяет класс [*Resource*](src/main/java/jpize/util/res/Resource.java) и cодержит дополнительные методы:

``` java
File file()

String absolutePath()

boolean isDir()
boolean isFile()

boolean create()
boolean mkdir()
boolean mkdirs()
boolean mkAll()

boolean delete()
void deleteOnExit()

FileResource child(String name)

FileOutputStream outStream()
ExtDataOutputStream outStreamExt()
PrintWriter writer(boolean autoFlush)
PrintWriter writer()

void writeBytes(byte[] bytes)
void writeString(String string, Charset charset)
void writeString(String string)
void appendString(String string, Charset charset)
void appendString(String string)

String[] list()
String[] list(FilenameFilter filter)
FileResource[] listResources()
FileResource[] listResources(FilenameFilter filter)
```



---
# TempFileResource

Класс [*TempFileResource*](src/main/java/jpize/util/res/TempFileResource.java) расширяет класс [*FileResource*](src/main/java/jpize/util/res/FileResource.java) и не cодержит дополнительных методов. 

> [!IMPORTANT]
> Не удаляется автоматически по умолчанию. Для этого нужно вызвать метод ```deleteOnExit()```




---
# InternalResource

Класс [*InternalResource*](src/main/java/jpize/util/res/InternalResource.java) расширяет класс [*Resource*](src/main/java/jpize/util/res/Resource.java) и не содержит дополнительных методов.



---
# URLResource

Класс [*URLResource*](src/main/java/jpize/util/res/URLResource.java) расширяет класс [*Resource*](src/main/java/jpize/util/res/Resource.java) и содержит дополнительные методы:

``` java
URL url()
String protocol()
String host()
```



---
# ZipResource

# Класс [*ZipResource*](src/main/java/jpize/util/res/ZipResource.java) расширяет класс [*Resource*](src/main/java/jpize/util/res/Resource.java) и содержит дополнительные методы:

``` java
ZipFile file()
ZipEntry entry()

boolean isDir()
boolean isFile()

ZipEntry[] listEntries()
String[] list()
ZipResource[] listResources()

String absolutePath()
```



---
# Examples
``` java
// info
Resource res = Resource.internal("/images/cat.jpg");

res.name();         // 'cat.jpg'
res.simpleName();   // 'cat'
res.extension();    // 'jpg'
res.path();         // 'images/cat.jpg'
res.absolutePath(); // '{...}/images/cat.jpg'
```
``` java
// read
Resource res = Resource.internal("/text/example.txt");

String text       = res.readString();
byte[] bytes      = res.readBytes();
ByteBuffer buffer = res.readByteBuffer();
StringList lines  = res.readLines();

// input
FastReader reader        = res.reader();
InputStream inStream     = res.inStream();
ExtDataInputStream input = res.extDataInput();
```
``` java
// external
ExternalResource res = Resource.external(".../external_file.txt");

// write
res.writeString(string);
res.appendString(string);
res.writeBytes(bytes);

PrintWriter writer         = res.writer();
FileOutputStream outStream = res.outStream();
ExtDataOutputStream output = res.extDataOutput();

// list folder
ExternalResource res = Resource.external(System.getProperty("home.user")); // home folder

String[] list = res.list();
String[] list = res.list(filenameFilter);
ExternalResource[] list = res.listResources();
ExternalResource[] list = res.listResources(filenameFilter);
```
``` java
// url
URLResource res = Resource.internal("https://icanhazip.com");

URL url = res.url();
String protocol = res.protocol(); // 'https'
String host = res.host();         // 'icanhazip.com'
```
``` java
// zip
ZipFile zipFile = new ZipFile("archive.zip");
ZipEntry zipEntry = zipFile.getEntry("dir/");

ZipResource res = Resource.zip(zipFile, zipEntry);

ZipFile zipFile     = res.file();
ZipEntry zipEntry   = res.entry();
String path         = res.path();   // "dir/"
String name         = res.name();   // "dir"
boolean isDirectory = res.isDir();  // true
boolean isFile      = res.isFile(); // false
String[] list       = res.list();   // ["dir/file.txt", "dir/dir2/", "dir/dir2/file.txt"]
ZipResource[] list  = res.listResources();
```