


---
# Resource

Класс [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) организует общий метод доступа к различным ресурсам:
* [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java) - файлы и папки
* [*TempFileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/TempFileResource.java) - временные файлы
* [*InternalResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/InternalResource.java) - внутренние ресурсы исполняемого файла (в проекте обычно находятся в папке 'resources')
* [*URLResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/URLResource.java) - удаленные (облачные) ресурсы
* [*ZipResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/ZipResource.java) - файлы и папки zip архива

Содержит следующие методы:

``` java
boolean exists() 

String path() // может быть относительным (не полным)

String name()       // название файла
String simpleName() // название файла без расширения
String extension()  // расширение файла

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

String toString() // возвращает путь к ресурсу
```

__Ресурсы создаются с помощью статических методов в классе [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java):__

```java
FileResource file(String path)
FileResource file(File file)
FileResource file(File parent, String child)
FileResource[] file(String... filepaths)
FileResource[] file(File... files)

TempFileResource temp(String prefix, String suffix, File directory)
TempFileResource temp(String prefix, String suffix)

InternalResource internal(String path)
InternalResource internal(Class<?> classLoader, String path)
InternalResource[] internal(String... paths)
InternalResource[] internal(Class<?> classLoader, String... paths)

URLResource url(URL url)
URLResource url(String url)
URLResource[] url(URL... urls)
URLResource[] url(String... urls)

ZipResource zip(ZipFile zipFile, ZipEntry entry)
ZipResource[] zip(ZipFile zipFile)
```



---
# FileResource

Класс [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java) расширяет класс [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) и cодержит дополнительные методы:

``` java
File file()

String absolutePath()

boolean isDir()
boolean isFile()

boolean create()
boolean mkdir()
boolean mkdirs()
boolean mkAll() // создает файл и путь до него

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

Класс [*TempFileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/TempFileResource.java) расширяет класс [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java) и не cодержит дополнительных методов. 

> [!IMPORTANT]
> Не удаляется автоматически по умолчанию. Для этого нужно вызвать метод ```deleteOnExit()```




---
# InternalResource

Класс [*InternalResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/InternalResource.java) расширяет класс [*Resource*](src/main/java/jpize/util/res/Resource.java) и не содержит дополнительных методов.



---
# URLResource

Класс [*URLResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/URLResource.java) расширяет класс [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) и содержит дополнительные методы:

``` java
URL url()
String protocol()
String host()
```



---
# ZipResource

# Класс [*ZipResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/ZipResource.java) расширяет класс [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) и содержит дополнительные методы:

``` java
ZipFile file() // файл архива
ZipEntry entry()

boolean isDir()
boolean isFile() // (не папка)

// нельзя вызывать для файла
ZipEntry[] listEntries() 
String[] list()
ZipResource[] listResources()

String absolutePath()
```