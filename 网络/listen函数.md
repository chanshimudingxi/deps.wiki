[[_TOC_]]

# 函数原型
>int listen(int sockfd, int backlog);

## backlog意义
>The backlog argument defines the maximum length to which the queue of pending connections for sockfd may grow.  If a  connection  request  arrives when the queue is full, the client may receive an error with an indication of ECONNREFUSED or, if the underlying protocol supports retransmission, the request may be ignored so that a later reattempt at connection succeeds.

backlog参数确定了sockfd的pending连接队列的最大长度。如果pending连接队列已满，客户端会收到“连接被拒绝”的错误，假如底层协议支持重试的话，服务器会直接忽略该请求，在连接成功的时候再重试。

>The  behavior of the backlog argument on TCP sockets changed with Linux 2.2.  Now it specifies the queue length for completely established sockets waiting to be accepted, instead of the number of incomplete connection requests.  The maximum length of the queue for incomplete  sockets  can  be set  using  /proc/sys/net/ipv4/tcp_max_syn_backlog.   When  syncookies are enabled there is no logical maximum length and this setting is ignored.

>If the backlog argument is greater than the value in /proc/sys/net/core/somaxconn, then it is silently truncated to that value; the default  value in this file is 128.  In kernels before 2.4.25, this limit was a hard coded value, SOMAXCONN, with the value 128.

backlog参数的行为在linux2.2以后已经被改变了。现在它代表将要被accept处理的已完成established队列的长度（也就是完成了三次握手的连接），而不再是未完成established的连接请求个数。未完成established的连接队列的最大长度由/proc/sys/net/ipv4/tcp_max_syn_backlog配置确定。如果启用了syncookies，那么该参数将被忽略，并且将不在逻辑上限制未完成established的连接队列长度。
如果backlog参数的值比/proc/sys/net/core/somaxconn配置要大的话，默认按somaxconn的值进行处理，值为128。在linux内核版本2.4.25之前，这个限制是一个硬编码值SOMAXCONN，值为128。


**注意: netstat 查看established状态的连接数量是backlog+1个，说明已完成established的连接队列的长度是backlog+1。**

# 未完成established的连接
由于backlog的限制作用主要是针对已完成established的连接。那么对于处于三次握手过程中连接，则由tcp协议栈提供的内核参数来进行设置。从服务器角度来说，本质就是关于收到syn包后的后续处理策略。
## SYN超时策略
试想一下，如果server端接到了clien发的SYN后回了SYN-ACK后 client掉线了，server端没有收到client回来的ACK，那么，这个连接处于一个中间状态，即没成功，也没失败。于是，server端如果 在一定时间内没有收到的TCP会重发SYN-ACK。在Linux下，默认重试次数由tcp_synack_retries确定。
>tcp_synack_retries
The tcp_synack_retries setting tells the kernel how many times to retransmit the SYN,ACK reply to an SYN request. In other words, this tells the system how many times to try to establish a passive TCP connection that was started by another host.
This variable takes an integer value, but should under no circumstances be larger than 255 for the same reasons as for the tcp_syn_retries variable. Each retransmission will take aproximately 30-40 seconds. The default value of the tcp_synack_retries variable is 5, and hence the default timeout of passive TCP connections is aproximately 180 seconds.
## SYN队列长度
对于server端，收到SYN包后，有一个专门的队列保存处于该状态下的连接情况，也就是未完成established的连接队列。
>tcp_max_syn_backlog
The tcp_max_syn_backlog variable tells your box how many SYN requests to keep in memory that we have yet to get the third packet in a 3-way handshake from. The tcp_max_syn_backlog variable is overridden by the tcp_syncookies variable, which needs to be turned on for this variable to have any effect. If the server suffers from overloads at peak times, you may want to increase this value a little bit.
This variable takes an integer value and is per default set to different values depending on how much memory you have. If you have less than 128 Mb of RAM, it is set to a maximum of 128 SYN backlog requests. If you have more than 128 Mb of RAM, it is set to 1024 SYN backlog requests.
Caution	
If this value is raised to a larger value than 1024 it would most probably be better to change the TCP_SYNQ_HSIZE value and recompile your kernel. The TCP_SYNQ_HSIZE variable is set in linux/include/tcp.h. This value should be set so to keep this formula true:
TCP_SYNQ_HSIZE*16<=tcp_max_syn_backlog
In other words, TCP_SYNQ_HSIZE times 16 should be smaller than or equal to tcp_max_syn_backlog.
## 关于SYN Flood攻击
一些恶意的人就为此制造了SYN Flood攻击——给服务器发了一个SYN后，就下线了，于是服务器需要默认重发tcp_synack_retries次才断开连接，这样，攻击者就可以把服务器的syn连接的队列耗尽，让正常的连接请求不能处理。所以解决办法有两个，第一个是设置tcp_synack_retries ，可以用他来减少重试次数；第二个是设置tcp_max_syn_backlog，可以增大SYN连接数；
### tcp_syncookies
对于Flood攻击，Linux下给了一个叫tcp_syncookies的 参数来应对这个事——当SYN队列满了后，TCP会通过源地址端口、目标地址端口和时间戳打造出一个特别的Sequence Number发回去（又叫cookie），如果是攻击者则不会有响应，如果是正常连接，则会把这个 SYN Cookie发回来，然后服务端可以通过cookie建连接（即使你不在SYN队列中）。请注意，请先千万别用tcp_syncookies来处理正常的大负载的连接的情况。 因为，synccookies是妥协版的TCP协议，并不严谨。
>tcp_syncookies
The tcp_syncookies variable is used to send out so called syncookies to hosts when the kernels syn backlog queue for a specific socket is overflowed. This means that if our host is flooded with several SYN packets from different hosts, the syn backlog queue may overflow, and hence this function starts sending out cookies to see if the SYN packets are really legit.
This variable is used to prevent an extremely common attack that is called a "syn flood attack". The tcp_syncookies variable takes an boolean value which can either be set to 0 or 1, where 0 means off. The default setting is to turn this function off.
Caution	
There has been a lot of discussions about the problems and flaws with syncookies in the past. Personally, I choose to look on SYN cookies as something fairly usefull, and since it is not causing any strangeness under normal operation, it should not be very dangerous. However, it may be dangerous, and you may want to see below.
The tcp_syncookies option means that under high load the system will make new connections without advanced features like ECN or SACK being used. If syncookies are being triggered during normal load rather than an attack you should tune the tcp queue length and the servers handling the load.
You must not use this facility to help a highly loaded server to stand down from legal connections. If you start to see syn flood warnings in your logs, and they show out to be legit connections, you may tune the tcp_max_syn_backlog, tcp_synack_retries and tcp_abort_on_overflow variables.

### tcp_abort_on_overflow 
对于正常的请求，你还可以通过设置 tcp_abort_on_overflow， 处理不过来干脆就直接拒绝连接了。
>tcp_abort_on_overflow
The tcp_abort_on_overflow variable tells the kernel to reset new connections if the system is currently overflowed with new connection attempts that the daemon(s) can not handle. What this means, is that if the system is overflowed with 1000 large requests in a burst, connections may be reset since we can not handle them if this variable is turned on. If it is not set, the system will try to recover and handle all requests.
This variable takes an boolean value (ie, 1 or 0) and is per default set to 0 or FALSE. Avoid enabling this option except as a last resort since it most definitely harm your clients. Before considering using this variable you should try to tune up your daemons to accept connections faster.

