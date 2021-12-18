[[_TOC_]]

# 前言
随着大家对服务器编程这个领域的认识越来越深刻，逐渐认识到有一些可以被抽象出来的领域对象，通过这些领域对象就可以实现对服务器编程这个领域的完整描述。这些个领域对象组合在一起就构成了所谓的服务器编程框架。
其实任何一个业务领域都是这样的发展过程，比如当下非常成熟的业务，电信和金融。这两个领域发展了这么多年，基本上诞生了一大批业务领域专家，通过大家的努力，逐渐抽象领域对象集，能够对这些个业务进行非常准确的描述。
抽象出领域对象的目的就是能够为业务实现计算机自动化提供方便，因为这些领域对象被认识的非常精确，可以直接抽象出来变成程序里面的语言元素。所谓的编程不就是通过语言元素和组织语言的规则把自然世界里面的事物描述清楚么。

# 服务器编程领域构成
进行了这么多年的服务器编程，随着时代的发展，到今天大家逐渐都认识到所谓的服务器编程其实就是并发+通信+业务。鉴于这两个领域都是非常的复杂的，但是对于我们这种工程人员来说，并不需要研究的十分透彻。我们只需要在前人的基础上，利用他们的研究成果，并且是一些**实用**的研究成果来达到我们的目的就行了。
# 服务器编程领域对象

## 通信领域对象
### 网络连接
在当下的互联网通信领域里面，基本上全是基于tcp/ip协议，这个没有什么好说的，基础的框架已经打好了，并且已经有了个这东西的直接抽象，那就是socket。
### 网络事件处理者
既然有了连接，那么就有基于这个连接上进行的通信，每次通信对于服务器来说就是个**事件**。所以就诞生了事件驱动的模型。比如类unix系统下的select、kqueue、poll、epoll模型。

## 业务领域对象
### 业务事件
这个**事件**相比于仅由通信包出发的事件来说更加具有通用性，泛指一切需要被处理的事物。
### 业务事件队列
存储事件的地方就叫做事件队列。
### 业务事件处理者
既然有了需要被处理的事物，那么就应该有对应的事物处理的方式，处理方式的提供者就是事件处理者。事件处理者一般就是一个线程。

## 并发领域对象
### 原子操作
cpu级别理解：由于cpu执行指令是无序的，原子操作能够使构成这个操作的“cpu指令集”能够有序执行。
领域级别理解：能够使操作执行的整个过程都处于同一个上下文里面。
所有的原子操作都是基于cpu上面的原子操作原语cas来进行实现的，而cas的实现则是通过cpu **锁** 住总线进行实现的。

### 锁
从上面可以得出结论，锁是实现原子操作的手段。cpu锁住总线得到了cpu指令级别的原子操作。
那么业务级锁住业务操作就可以实现业务级别的原子操作。这里所说的能够锁住业务操作的东西就是我们常说的**互斥锁**。其实有时候我们的业务所需要的原子操作可能并不是很大，也就是说不需要**互斥锁**这样的东西，可以通过cpu级别的原子操作原语来进行实现，达到同样有业务级别原子操作的效果，这样的手段就叫做**乐观锁**，也就是所谓的**无锁编程**。
如果这样没法理解的话，可以把cpu级别当做一维空间，而业务级别当做二维空间。对于自己所属那维空间来说，要实现原子操作的话只有两种手段：要么利用自己这维的锁，要么利用比自己低一个维的原子操作。
利用自己这维的锁就是**互斥锁**，也可以叫做**悲观锁**。利用比自己低一个维的原子操作就是**乐观锁**，也就是相对于自己这维度来说的**无锁编程**。

### 线程

CPU调度的基本单位，也就是能够在CPU维度里进行并发的对象。

# 服务器常用编程模型
服务器主要有两大功能：管理连接，传递信息。

## 管理连接
管理连接，因为连接的本质其实就是个描述符，在计算机里就是一个整型。为了知道连接上是否有通信信息的到来，系统内核已经提供给了我们能很好的管理方式，也就是常用的select/epoll描述符多路复用模型。当然这个模型只是知道哪些连接上面有通信信息的到来，并不能对到来的信息做管理和控制。 
所以我们需要有在业务层面管理连接的方式，也就是根据连接所处的业务状态去进行处理。管理的连接的数据结构根据业务的不同去选择，比如树形结构、数组结构和链表结构等。但是处理模型终究只有一个，那就是状态机模型。每个连接都是在不同的业务状态之间进行迁移，所以针对每个连接都要有一个数据结构来记录这个连接的详细上下文信息。

## 传递信息
传递信息那就更简单了，首先要有一个存储连接信息到来的缓冲区，包括发送缓冲区和接收缓冲区。这个系统已经提供了，但是针对用户层的缓冲区还是需要自己来设计，最好是能够做到可控。接下来就是只要把信息进行整理发送给终端client或者路由给后端server就行了。

## 业务领域描述
由于操作系统没有把连接抽象成业务想要的形式，在业务层自己需要定义一个表示连接的抽象，用类`SocketBase`表示。
业务层面管理这个连接，需要有存储连接的容器，同时能管理连接上发生的事件，用`SocketContainer`表示。`SocketContainer`对`epoll`和`select`工具进行抽象，同时把`SocketBase`放在容器里。
连接上承载的信息是数据流或数据报的格式，需要转换为业务可以解析的协议，用`ProtoParser`表示。

### SocketBase
```
class SocketBase{
static bool Listen(int port, int backlog, SocketContainer *pContainer, ProtoParser* handler);
public:
    virtual void HandleRead() = 0;	//给SocketContainer回调
    virtual void HandleWrite() = 0;	//给SocketContainer回调
    virtual void HandleError() = 0;	//给SocketContainer回调
    virtual void HandleTimeout() = 0;//给SocketContainer回调
    virtual bool SendPacket(const char* data, size_t size) = 0;	//发送数据
    virtual void Close() = 0;	//关闭连接
private:
    int m_fd;	                        //描述符id
    SocketState m_state;	        //连接状态
    SocketType  m_type;			//连接类型
    time_t m_createTime;	        //连接创建时间（utc时间）
    time_t m_lastAccessTime;	        //连接上次处理时间（utc时间）
    struct sockaddr_in m_peerAddr;	//终端端地址
    int m_timeout;                      //连接超时时间（单位是秒，0表示永不超时）
    SocketContainer *m_container;      	//容器
    ProtoParser* m_handler;           	//协议解析器
    SocketBuffer* m_recvbuffer;	        //接收缓冲区
};
```
```
void SocketBase::HandleRead() {
    int n = recv(m_fd, buffer, 4096, 0);
	
    //追加到缓冲区
    m_recvbuffer.append(buffer, n);
    
    //协议解析
    int pn = ProtoParser::HandlePacket(m_recvbuffer.data(), m_recvbuffer.size());
	
    //清空缓冲区中处理完的数据
    m_recvbuffer.erase(n);
}
```
### SocketContainer
```
class SocketContainer{
public:
    //管理连接 epoll_ctl 
    virtual bool AddSocket(SocketBase* s, uint64_t events) = 0;
    virtual bool ModSocket(SocketBase* s, uint64_t events) = 0;
    virtual bool DelSocket(SocketBase* s)  = 0;
    //处理就绪的连接 epoll_wait
    virtual void HandleSockets() = 0;
    virtual int  SocketNum() = 0;
};
```
```
void SocketContainer::HandleSockets(){
    //事件容器里拿出所有描述符
    int ready = epoll_wait(m_epfd, m_events, m_maxFdCount, m_maxFdEventWaitTime);
    //处理每个描述符
    for (int i = 0; i < ready; ++i) {
        int fd = m_events[i].data.fd;
        //连接容器里获取描述符对应的连接
        SocketBase *s = SocketContainer.get(fd);
        if (EPOLLERR == (m_events[i].events & EPOLLERR)) {
            s->HandleError();
            continue;
        }		
        if(EPOLLIN == (m_events[i].events & EPOLLIN)){
            //处理可读的连接
            s->HandleRead();
        }
        if(EPOLLOUT == (m_events[i].events & EPOLLOUT)){
            s->HandleWrite();
        }
    }
}

```
### ProtoParser
```
class ProtoParser{
public:
    virtual int	HandlePacket(const char* data, size_t size, SocketBase* s) = 0;
}
```
### 核心业务逻辑
本质上就是一个事件循环，针对描述符上发生的事件进行处理。
```
//监听
SocketBase::Listen();
while(true){
    //处理就绪的连接
    SocketContainer::HandleSockets();
}
```