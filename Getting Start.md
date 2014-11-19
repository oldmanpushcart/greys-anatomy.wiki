## **Greys入门**

### 启动Greys

启动范例
./greys \<PID\>[@IP:PORT]

 * PID：目标Java进程ID（请确保执行当前执行命令的用户必须有足够的权限操作对应的Java进程）
 * IP: 目标服务器IP地址，当远程服务开启之后，其他人可以通过指定IP的形式加载到对应目标机器的Java进程中，从而实现远程协助。专门用于解决目标主机账号没有权限，但对方兄弟却非常需要你支援的时候。Greys允许多个用户同时访问，并且各自的命令不会相互干扰执行。
 * PORT: 目标服务器端口号，同一个Java进程能通过不同的端口号挂载不同版本的Greys（虽然我挺怀疑这样做的目的），但设计端口号的初心则是希望解决同台机器上存在多个Java进程需要被Greys分析的情况，默认的端口号是3658，如果不做区分则会引起端口冲突。

### 会话与任务

Greys是一个C/S架构的程序，所以当Client访问到Server时，Server会维护一个session（会话），以及session的心跳、超时机制。Job（任务）机制则是建立在session的基础上，所有的命令交互都会创建一个Job，并且产生对应的文件进行输出缓冲。

Job伴随着命令的生命周期而存在，命令分两种：1.立即返回；2.等待中止。其中立即返回的命令定义是：敲下命令后Server端立即返回最终结果，后续无持续反馈信息，释放Client对输入的锁定，重新开放让用户输入信息，比如`version`、`sc`、`sm`等。等待中止的命令则是需要用户主动输入`Ctrl+D`完成的命令中止操作。命令执行后无法立即返回最终结果，而是不断的将中间产生的输出源源不断的输出到客户端中，这种命令比如`jstack`、`monitor`等。

当session关闭时，所有挂在session的job也会立即被关闭。

### 重要命令

<table>
<tr><th>命令</th><th>命令说明</th></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#help">help</a></td><td>查看命令的帮助文档，每个命令和参数都有很详细的说明。</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#sc">sc</a></td><td>查看JVM已加载的类信息</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#sm">sm</a></td><td>查看已加载的方法信息</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#monitor">monitor</a></td><td>方法执行监控</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#javascript">javascript</a></td><td>JavaScript脚本增强</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#profiler">profiler</a></td><td>渲染调用链路，并输出链路以及链路上每个节点上的耗时</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#watch">watch</a></td><td>方法执行数据观测</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#tt">tt</a></td><td>方法执行数据的时空隧道，记录下指定方法每次调用的入参和返回信息，并能对这些不同的时间下调用进行观测。</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#jstack">jstack</a></td><td>输出当前方法被调用的调用路径</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#shutdown">shutdown</a></td><td>关闭greys服务端</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#quit">quit</a></td><td>退出greys客户端</td></tr>
<tr><td><a target="_blank" href="https://github.com/oldmanpushcart/greys-anatomy/wiki/Commands#version">version</a></td><td>输出当前目标Java进程所加载的Greys版本号</td></tr>
</table>

### 重要类结构

 用于watch/tt命令(express中的p入参)，javascript命令的重要数据结构
```
Advice
   |-Target target (探测目标)
   |     |-String targetClassName (探测目标类)
   |     |
   |     |-String targetBehaviorName   (探测方法/构造器)
   |     |
   |     |-Object targetThis  (探测目标实例)
   |              |-String name
   |-Object[] params   (调用参数)
   |-Object returnObj      (返回值)
   |-Throwable throwException   (抛出异常)
```

 用于javascript、普通AdviceListener回调时的时候数据信息的数据结构
OutPut：输出器
```java
OutPut (PrintWriter)
   |-println(String msg)   (打印)
```

 TLS（threadlocal），用户并发环境下Thread的沟通问题。
```java
 TLS  (threadLocal)
  |-put(String key,Object value)
  |
  |-get(String key)
```