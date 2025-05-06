# Examples

``` java
// read internal
Resource res = Resource.internal("/files/file.txt");
System.out.println(res.readString());
```
``` java
// write file
FileResource res = Resource.file("./files/file.txt");
res.mkAll(); // create dirs and file
res.writeString("Hello, World!");
```
``` java
// temporary file
FileResource res = Resource.temp("temp-file-", ".txt");
res.deleteOnExit();
// write & read
res.writeString("Hello, World!");
System.out.println(res.readString());
```
``` java
// read URL content
Resource res = Resource.url("https://example.url");
System.out.println(res.readString());
```
``` java
// zip
ZipFile archive = new ZipFile("./archive.zip");
ZipResource[] resources = Resource.zip(archive);
// list resources
for(ZipResource res: resources)
    System.out.println(res.path());
```



---
# Resource

The [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) class generalize resources access method:
* [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java) - files and directories
* [*TempFileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/TempFileResource.java) - temporary files
* [*InternalResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/InternalResource.java) - executable file internal resources (in project usually located in 'resources' folder)
* [*URLResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/URLResource.java) - remote resources
* [*ZipResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/ZipResource.java) - zip archive files and directories

Contains following methods:

``` java
boolean exists() 

String path() // os generalized, may be relative

String name()       // file name
String simpleName() // file name without extension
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
TempFileResource asTempRes()
InternalResource asInternalRes()
URLResource asUrlRes()
ZipResource asZipRes()

String toString() // returns resource path
```

__Instances creates with [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) class static methods:__

```java
FileResource file(String path)
FileResource file(Path path)
FileResource file(File file)
FileResource file(File parent, String child)
FileResource[] file(String... paths)
FileResource[] file(Path... paths)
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

The [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java) class extends [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) and contains additional methods:

``` java
File file()

String absolutePath()
Path toPath()

boolean isDir()
boolean isFile()

boolean create()
boolean createWithParents() // creates file and path directories
boolean mkdir()
boolean mkdirs()

boolean renameTo(File dst)
boolean renameTo(FileResource dst)
boolean rename(String name, boolean overwrite)
boolean rename(String name) // overwrite=false

FileResource move(Path target, CopyOption... options)
FileResource move(String targetPath, CopyOption... options)

FileResource copy(Path target, CopyOption... options)
FileResource copy(String targetPath, CopyOption... options)

boolean delete()
void deleteOnExit()

FileResource parent()
File parentFile()
String parentPath()

FileResource child(String name)
FileResource createChildFile(String name)
FileResource createChildDir(String name)

FileOutputStream outStream()
ExtDataOutputStream outStreamExt()

PrintWriter writer(boolean autoFlush, Charset charset)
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

> [!IMPORTANT]
> When renaming or moving, the resource will not be relinked to the new file.



---
# TempFileResource

The [*TempFileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/TempFileResource.java) class extends [*FileResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/FileResource.java). 

> [!IMPORTANT]
> Doesn't automatically delete if ```deleteOnExit()``` is not called.




---
# InternalResource

The [*InternalResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/InternalResource.java) class extends [*Resource*](src/main/java/jpize/util/res/Resource.java).



---
# URLResource

The [*URLResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/URLResource.java) class extends [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) and contains additional methods:

``` java
URL url()
String protocol()
String host()
```



---
# ZipResource

The [*ZipResource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/ZipResource.java) class extends [*Resource*](https://github.com/generaloss/jpize-utils/tree/master/src/main/java/jpize/util/res/Resource.java) and contains additional methods:

``` java
ZipFile file() // archive file
ZipEntry entry()

boolean isDir()
boolean isFile() // (not dir)

// cannot be called for file
ZipEntry[] listEntries() 
String[] list()
ZipResource[] listResources()

String absolutePath()
```