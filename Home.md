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

And a `tcpdump`:

```
tcpdump: listening on lo, link-type EN10MB (Ethernet), capture size 65535 bytes
21:52:59.883553 IP (tos 0x0, ttl 64, id 61960, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [S], cksum 0xfe30 (incorrect -> 0x65e9), seq 2142315354, win 32792, options [mss 16396,sackOK,TS val 109367634 ecr 0,nop,wscale 6], length 0
21:52:59.883566 IP (tos 0x0, ttl 64, id 0, offset 0, flags [DF], proto TCP (6), length 60)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [S.], cksum 0xfe30 (incorrect -> 0xc987), seq 751409096, ack 2142315355, win 32768, options [mss 16396,sackOK,TS val 109367634 ecr 109367634,nop,wscale 6], length 0
21:52:59.883576 IP (tos 0x0, ttl 64, id 61961, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xb0aa), seq 2142315355, ack 751409097, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.883629 IP (tos 0x0, ttl 64, id 61962, offset 0, flags [DF], proto TCP (6), length 224)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [P.], cksum 0xfed4 (incorrect -> 0x257b), seq 2142315355:2142315527, ack 751409097, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 172
21:52:59.883637 IP (tos 0x0, ttl 64, id 18075, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [.], cksum 0xfe28 (incorrect -> 0xafee), seq 751409097, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884477 IP (tos 0x0, ttl 64, id 18076, offset 0, flags [DF], proto TCP (6), length 69)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe39 (incorrect -> 0xf010), seq 751409097:751409114, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 17
21:52:59.884504 IP (tos 0x0, ttl 64, id 61963, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xafed), seq 2142315527, ack 751409114, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884566 IP (tos 0x0, ttl 64, id 18077, offset 0, flags [DF], proto TCP (6), length 89)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe4d (incorrect -> 0x0c2b), seq 751409114:751409151, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 37
21:52:59.884573 IP (tos 0x0, ttl 64, id 61964, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xafc8), seq 2142315527, ack 751409151, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884639 IP (tos 0x0, ttl 64, id 18078, offset 0, flags [DF], proto TCP (6), length 89)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe4d (incorrect -> 0xee89), seq 751409151:751409188, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 37
21:52:59.884661 IP (tos 0x0, ttl 64, id 61965, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xafa3), seq 2142315527, ack 751409188, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884725 IP (tos 0x0, ttl 64, id 18079, offset 0, flags [DF], proto TCP (6), length 78)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe42 (incorrect -> 0x05cf), seq 751409188:751409214, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 26
21:52:59.884744 IP (tos 0x0, ttl 64, id 61966, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xaf89), seq 2142315527, ack 751409214, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884846 IP (tos 0x0, ttl 64, id 18080, offset 0, flags [DF], proto TCP (6), length 73)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe3d (incorrect -> 0x4642), seq 751409214:751409235, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 21
21:52:59.884867 IP (tos 0x0, ttl 64, id 61967, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xaf74), seq 2142315527, ack 751409235, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884929 IP (tos 0x0, ttl 64, id 18081, offset 0, flags [DF], proto TCP (6), length 98)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe56 (incorrect -> 0xdad5), seq 751409235:751409281, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 46
21:52:59.884935 IP (tos 0x0, ttl 64, id 61968, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xaf46), seq 2142315527, ack 751409281, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.884982 IP (tos 0x0, ttl 64, id 18082, offset 0, flags [DF], proto TCP (6), length 54)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0xfe2a (incorrect -> 0xa222), seq 751409281:751409283, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 2
21:52:59.885002 IP (tos 0x0, ttl 64, id 61969, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xaf44), seq 2142315527, ack 751409283, win 513, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.885192 IP (tos 0x0, ttl 64, id 18083, offset 0, flags [DF], proto TCP (6), length 835)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [P.], cksum 0x0138 (incorrect -> 0x9ae0), seq 751409283:751410066, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 783
21:52:59.885212 IP (tos 0x0, ttl 64, id 61970, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [.], cksum 0xfe28 (incorrect -> 0xac1d), seq 2142315527, ack 751410066, win 537, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.885368 IP (tos 0x0, ttl 64, id 18084, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [F.], cksum 0xfe28 (incorrect -> 0xac24), seq 751410066, ack 2142315527, win 529, options [nop,nop,TS val 109367634 ecr 109367634], length 0
21:52:59.885886 IP (tos 0x0, ttl 64, id 61971, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.36738 > 127.0.0.1.8000: Flags [F.], cksum 0xfe28 (incorrect -> 0xac1a), seq 2142315527, ack 751410067, win 537, options [nop,nop,TS val 109367635 ecr 109367634], length 0
21:52:59.885901 IP (tos 0x0, ttl 64, id 18085, offset 0, flags [DF], proto TCP (6), length 52)
    127.0.0.1.8000 > 127.0.0.1.36738: Flags [.], cksum 0xfe28 (incorrect -> 0xac21), seq 751410067, ack 2142315528, win 529, options [nop,nop,TS val 109367635 ecr 109367635], length 0
```