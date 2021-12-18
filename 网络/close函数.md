[[_TOC_]]

[TIME_WAIT介绍文章](https://vincent.bernat.im/en/blog/2014-tcp-time-wait-state-linux)
# TIME_WAIT概念
## TIME_WAIT的产生条件
主动关闭方在发送四次挥手的最后一个ACK会变为TIME_WAIT状态，保留次状态的时间为两个MSL（linux里一个MSL为30s，是不可配置的）
## TIME_WAIT两个MSL的作用
可靠安全的关闭TCP连接。比如网络拥塞，主动方最后一个ACK被动方没收到，这时被动方会对FIN开启TCP重传，发送多个FIN包，在这时尚未关闭的TIME_WAIT就会把这些尾巴问题处理掉，不至于对新连接及其它服务产生影响。
## TIME_WAIT占用的资源
少量内存（查资料大概4K）和一个fd。
## TIME_WAIT关闭的危害
	1-网络情况不好时，如果主动方无TIME_WAIT等待，关闭前个连接后，主动方与被动方又建立起新的TCP连接，这时被动方重传或延时过来的FIN包过来后会直接影响新的TCP连接；
	
	2-同样网络情况不好并且无TIME_WAIT等待，关闭连接后无新连接，当接收到被动方重传或延迟的FIN包后，会给被动方回一个RST包，可能会影响被动方其它的服务连接。

# TIME_WAIT相关系统参数
| 参数（路径+文件）| 默认值| 描述|
| ------------- |:-------------|-----|
|/proc/sys/net/ipv4/tcp_timestamps | (Boolean; default: enabled; since Linux 2.2)|Enable RFC 1323 TCP timestamps. 用来设置TCP是否启用时间戳选项|
|/proc/sys/net/ipv4/tcp_tw_recycle |(Boolean; default: disabled; since Linux 2.4)|Enable fast recycling of TIME_WAIT sockets.  Enabling this option is not recommended since this causes problems when working with NAT (Net-work Address Translation).|
|/proc/sys/net/ipv4/tcp_tw_reuse|(Boolean; default: disabled; since Linux 2.4.19/2.6)|Allow  to  reuse  TIME_WAIT  sockets  for  new  connections  when  it  is  safe  from protocol viewpoint.  It should not be changed without advice/request of technical experts.|

>注：tcp_timestamps默认是开启的的，如果还开启tcp_tw_recycle，60s（timewai时间）内同一源ip主机的socket connect请求中的timestamp必须是递增的。对于服务端，同一个源ip可能会是NAT后很多机器，这些机器timestamp递增性无可保证，服务器会拒绝非递增请求连接，直接导致不能三次握手。
>注：tcp_tw_reuse只对主动发起连接的那方有效。

| 参数（路径+文件）| 默认值| 描述|
| ------------- |:-------------|-----|
|/proc/sys/net/ipv4/tcp_max_tw_buckets| (integer; default: see below; since Linux 2.4)|The maximum number of sockets in TIME_WAIT state allowed in the system.   This  limit  exists  only  to  prevent  simple  denial-of-service attacks.   The  default  value  of  NR_FILE*2 is adjusted depending on the memory in the system.  If this number is exceeded, the socket is closed and a warning is printed.|
|/proc/sys/net/ipv4/tcp_fin_timeout| (integer; default: 60; since Linux 2.2)|This specifies how many seconds to wait for a final FIN packet before the socket is forcibly closed.  This is strictly a violation  of  the TCP specification, but required to prevent denial-of-service attacks.  In Linux 2.2, the default value was 180.|

# SO_REUSEADDR
Indicates that the rules used in validating addresses supplied in a bind(2) call should allow reuse of local addresses.  For AF_INET  sockets  this means that a socket may bind, except when there is an active listening socket bound to the address.  When the listening socket is bound to INADDR_ANY with a specific port then it is not possible to bind to this port for  any  local  address.   Argument  is  an  integer boolean flag。

|SO_REUSEADDR|       socketA     |   socketB      | Result|
| ------------------|------------------| --------------|--------|
|ON/OFF       |192.168.0.1:21   |192.168.0.1:21    |Error (EADDRINUSE)|
|ON/OFF       |192.168.0.1:21      |10.0.0.1:21    |OK|
|ON/OFF       |10.0.0.1:21   |192.168.0.1:21    |OK|
|OFF          |0.0.0.0:21   |192.168.1.0:21    |Error (EADDRINUSE)|
|OFF          |192.168.1.0:21       |0.0.0.0:21    |Error (EADDRINUSE)|
|ON           |0.0.0.0:21   |192.168.1.0:21    |OK|
|ON           |192.168.1.0:21       |0.0.0.0:21    |OK|
|ON/OFF       |0.0.0.0:21       |0.0.0.0:21    |Error (EADDRINUSE)|
在开启重用的情况下，只有ip:port完全相同才认为是相同的地址；没有开启的话，只要端口被占用就出错。所以这个在端口相同的情况下，针对ip（也就是addr）而言的。只有使用bind的时候才考虑这个玩意，因为可能存在TIME_WAIT的连接导致bind出错。

# SO_REUSEPORT (since Linux 3.9)
Permits multiple AF_INET or AF_INET6 sockets to be bound to an identical socket address.  This option must be set on each socket (including the first socket) prior to calling bind(2) on the socket.  To prevent port hijacking, all of the processes binding to the same address must have the same effective UID.  This option can be employed with both TCP and UDP sockets.
For TCP sockets, this option allows accept(2) load distribution in a multi-threaded server to be improved by using a distinct listener socket for each thread.  This provides improved load distribution as compared to traditional techniques suchusing a single accept(2)ing thread that distributes connections, or having multiple threads that compete to accept(2) from the same socket.
For UDP sockets, the use of this option can provide betterdistribution of incoming datagrams to multiple processes (or threads) as compared to the traditional technique of having multiple processes compete to receive datagrams on the same socket.


​       
​              


​              