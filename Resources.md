## [Resource](src/main/java/jpize/util/res) Concept

The [*Resource*](src/main/java/jpize/util/res/Resource.java) class provides access to files and folders and is extended by:
* *ExternalResource* - (in filesystem)
* *InternalResource* - (in resources folder / jar archive root)
* *URLResource* - (remote url resource)

---
The [*InternalResource*](src/main/java/jpize/util/res/InternalResource.java) class can only read files (because they can only be placed in the resource folder in the project or in the .jar archive root).

``` java
// Internal Resource creating methods:
InternalResource res = Resource.internal(path);
InternalResource res = Resource.internal(classLoader, path);

InternalResource[] resources = Resource.internal(paths);
InternalResource[] resources = Resource.internal(classLoader, paths);
```

The [*ExternalResource*](src/main/java/jpize/util/res/ExternalResource.java) class has additional options:
* write to files
* create and delete files and folders
* list resources in folder

``` java
// External Resource creating methods:
ExternalResource res = Resource.external(filepath);
ExternalResource res = Resource.external(file);
ExternalResource res = Resource.external(parentFile, childString);

ExternalResource[] resources = Resource.external(filepaths);
ExternalResource[] resources = Resource.external(files);
```

The [*URLResource*](src/main/java/jpize/util/res/URLResource.java) class can download data

``` java
// URL Resource creating methods:
URLResource res = Resource.url(url);
URLResource res = Resource.url(urlString);

URLResource[] resources = Resource.url(urls);
URLResource[] resources = Resource.url(urlsString);
```

The [*ZipResource*](src/main/java/jpize/util/res/ZipResource.java) class can download data
``` java
// ZIP Resource creating methods:
ZipResource res = Resource.zip(zipFile, zipEntry);
ZipResource[] resources = Resource.zip(zipFile);
```

---

Examples:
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