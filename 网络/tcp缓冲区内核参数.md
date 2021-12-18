[[_TOC_]]
# /proc/sys/net目录
　　所有的TCP/IP参数都位于/proc/sys/net目录下（请注意，对/proc/sys/net目录下内容的修改都是临时的，任何修改在系统重启后都会丢失），例如下面这些重要的参数：

| 参数（路径+文件）| 描述| 默认值|
| ------------- |:-------------|-----|
|/proc/sys/net/core/rmem_default| 默认的TCP数据接收窗口大小（字节）。|124928|
|/proc/sys/net/core/rmem_max| 最大的TCP数据接收窗口（字节）。|124928|
|/proc/sys/net/core/wmem_default|默认的TCP数据发送窗口大小（字节）。|124928|
|/proc/sys/net/core/wmem_max|最大的TCP数据发送窗口（字节）。|124928|
|/proc/sys/net/core/optmem_max|表示每个套接字所允许的最大缓冲区的大小。|20480|
|/proc/sys/net/ipv4/tcp_mem|确定TCP栈应该如何反映内存使用，每个值的单位都是内存页（通常是4KB）。第一个值是内存使用的下限；第二个值是内存压力模式开始对缓冲区使用应用压力的上限；第三个值是内存使用的上限。在这个层次上可以将报文丢弃，从而减少对内存的使用。对于较大的BDP可以增大这些值（注意，其单位是内存页而不是字节）。|93696   124928  187392|
|/proc/sys/net/ipv4/tcp_rmem|为自动调优定义socket使用的内存。第一个值是为socket接收缓冲区分配的最少字节数；第二个值是默认值（该值会被rmem_default覆盖），缓冲区在系统负载不重的情况下可以增长到这个值；第三个值是接收缓冲区空间的最大字节数（该值会被rmem_max覆盖）。|4096    87380   3997696|
|/proc/sys/net/ipv4/tcp_wmem|为自动调优定义socket使用的内存。第一个值是为socket发送缓冲区分配的最少字节数；第二个值是默认值（该值会被wmem_default覆盖），缓冲区在系统负载不重的情况下可以增长到这个值；第三个值是发送缓冲区空间的最大字节数（该值会被wmem_max覆盖）。|4096    16384   3997696|
|/proc/sys/net/ipv4/tcp_window_scaling|启用RFC 1323定义的window scaling，要支持超过64KB的TCP窗口，必须启用该值（1表示启用），TCP窗口最大至1GB，TCP连接双方都启用时才生效。|1|

# /etc/sysctl.conf文件
　　/etc/sysctl.conf是一个允许你改变正在运行中的Linux系统的接口。它包含一些TCP/IP堆栈和虚拟内存系统的高级选项，可用来控制Linux网络配置，由于/proc/sys/net目录内容的临时性，建议把TCPIP参数的修改添加到/etc/sysctl.conf文件, 然后保存文件，使用命令“/sbin/sysctl –p”使之立即生效。
