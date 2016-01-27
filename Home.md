Some system calls from `python -m SimpleHTTPServer`:

```
select(4, [3], [], [], {0, 500000})     = 1 (in [3], left {0, 446037})
accept(3, {sa_family=AF_INET, sin_port=htons(36737), sin_addr=inet_addr("127.0.0.1")}, [16]) = 4
recvfrom(4, "GET /main.c HTTP/1.1\r\nUser-Agent"..., 8192, 0, NULL, NULL) = 172
getcwd("/home/vagrant/code/minihttp", 1024) = 28
stat("/home/vagrant/code/minihttp/main.c", {st_mode=S_IFREG|0664, st_size=783, ...}) = 0
open("/home/vagrant/code/minihttp/main.c", O_RDONLY) = 5
fstat(5, {st_mode=S_IFREG|0664, st_size=783, ...}) = 0
open("/etc/hosts", O_RDONLY|O_CLOEXEC)  = 6
fstat(6, {st_mode=S_IFREG|0644, st_size=253, ...}) = 0
mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7ff86a747000
read(6, "127.0.0.1\tlocalhost\n127.0.1.1\tpr"..., 4096) = 253
close(6)                                = 0
munmap(0x7ff86a747000, 4096)            = 0
stat("/etc/localtime", {st_mode=S_IFREG|0644, st_size=118, ...}) = 0
write(2, "localhost - - [27/Jan/2016 21:42"..., 66localhost - - [27/Jan/2016 21:42:59] "GET /main.c HTTP/1.1" 200 -
) = 66
sendto(4, "HTTP/1.0 200 OK\r\n", 17, 0, NULL, 0) = 17
sendto(4, "Server: SimpleHTTP/0.6 Python/2."..., 37, 0, NULL, 0) = 37
sendto(4, "Date: Wed, 27 Jan 2016 21:42:59 "..., 37, 0, NULL, 0) = 37
sendto(4, "Content-type: text/plain\r\n", 26, 0, NULL, 0) = 26
fstat(5, {st_mode=S_IFREG|0664, st_size=783, ...}) = 0
sendto(4, "Content-Length: 783\r\n", 21, 0, NULL, 0) = 21
sendto(4, "Last-Modified: Wed, 27 Jan 2016 "..., 46, 0, NULL, 0) = 46
sendto(4, "\r\n", 2, 0, NULL, 0)        = 2
fstat(5, {st_mode=S_IFREG|0664, st_size=783, ...}) = 0
mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7ff86a747000
read(5, "#include <stdio.h>\n#include <std"..., 16384) = 783
read(5, "", 12288)                      = 0
sendto(4, "#include <stdio.h>\n#include <std"..., 783, 0, NULL, 0) = 783
read(5, "", 16384)                      = 0
close(5)                                = 0
munmap(0x7ff86a747000, 4096)            = 0
shutdown(4, 1 /* send */)               = 0
close(4)                                = 0
```