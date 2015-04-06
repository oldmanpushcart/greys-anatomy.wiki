# 常见问题答疑

## 安装问题

1. **安装失败**

   ```shell
$:>curl -sLk http://ompc.oss.aliyuncs.com/greys/install.sh|ksh
Download... greys.zip
download file failed!
```

   - **问：**
   
     为什么我在安装Greys的时候失败了？
   
   - **答：**
   
     Greys的安装脚本首先先从阿里云上下载`greys.zip`，然后进行解压、安装。所以必须要求执行安装脚本的用户必须有对当前目录的写权限，一般出现这个问题，可以检查`网络`、`磁盘空间`以及`当前目录是否有写权限`。

1. **安装目录**

   - **问：**
   
     如果我在`/tmp/`目录下执行安装脚本，请问Greys会怎么安装？
   
   - **答：**

     安装在`/tmp/greys/`目录下，该目录下一共有两个文件
     
     - `/tmp/greys/greys.jar`
     - `/tmp/greys/greys`

     其中`greys.jar`为greys的程序主体，启动类、加载类都在这个jar包当中。`greys`为一个可执行脚本，用`KSH`编写，为Greys的入口。
     
     以上两个文件构成了Greys的全部。
     
1. **如何删除**

   - **问：**

     安装的Greys如何进行删除？
   
   - **答：**

     Greys是一个绿色环保软件，不会修改你的`注册表`，也不会在`$HOME`目录下偷偷创建什么隐藏文件，你需要的就是直接删除。

## 启动问题

1. **启动报`Operation not permitted`错误**

   - **问：**

     我在启动Greys的时候报这样的错误
     
     ```shell
     $:> ./greys  11064
     start greys failed, because : Operation not permitted
     ```
   
   - **答：**

     Greys要求执行执行启动命令的用户必须拥有和目标进程ID同样的权限（在这个Case中，目标进程ID为`11064`），否则JVM将无法挂载Greys对应的jar包
     
     
1. **启动报`No such process`错误**

   - **问：**

     我在启动Greys的时候报这样的错误
     
     ```shell
     $:> ./greys  11063
     start greys failed, because : No such process
     ```
   
   - **答：**

     目标进程ID不存在。报这样的错误，请核对你的目标进程是否存在。
     
     
1. **启动报`Unable to open socket file: target process not responding or HotSpot VM not loaded`**

      - **问：**

     我在启动Greys的时候报这样的错误
     
     ```shell
     $:> sudo -u admin ./greys  12592
     密码：
     start greys failed, because : Unable to open socket file: target process not responding or HotSpot VM not loaded
     ```
   
   - **答：**

     目标进程ID不是JVM进程，或目标JVM进程不支持加载操作，比如低于JDK6的版本等。
     一般遇到这种问题一定要非常小心谨慎的执行，如果对方进程编程不严谨，很可能会让对方进程CORE掉。上次我就弄死了个nginx的worker -_-!!
   

1. **远程启动报`target{xxx.xxx.xxx.xxx:yyyy} RMI was shutdown, console will be exit.`**

      - **问：**

     ```shell
     $:> ksh ./greys 24654@10.232.12.102:3658
target{10.232.12.102:3658} RMI was shutdown, console will be exit.
     ```
   
   - **答：**

     当目标进程已经被加载上Greys之后，只要对外公布进程ID和对应的端口号，外边的用户就可以直接通过Greys直接利用RMI协议进行远程访问。
     
     但如果对方JVM参数中强制指定了`java.rmi.server.hostname`之后，这一切就变样了，如果这个参数背后的值是对的，那你还有机会能正确访问，否则将会被Greys自动纠正为`127.0.0.1`，这样外边的用户就无法远程通过RMI来远程访问了。
     
     这是一个BUG，我还没有办法进行修复。RMI已经造成了我很多困惑，如果有机会，我真想直接使用socket重写一次。


## 使用问题

1. **哪些命令会导致性能问题**

   Greys的大部分命令性能开销都非常低廉，当然前提是一次性操作的类不要太多。
   
   但仍有部分的命令会非常消耗性能，其中最著名的就是`profiler`命令了，其最大的开销就在于需要将指定链路上所有的类都进行渲染，无论这个类在本次是否使用到。

## 其他问题

1. **为什么选用KSH**

   - **问：** 
   
     在众多Linux的SHELL版本中，为什么选择不常见的`KSH`作为Greys的下载、启动脚本？是否会造成部分机器不兼容的问题？
   
   - **答：** 
   
     会！曾经我就遇到过反馈他们的Greys因为`KSH`的原因无法完成安装，尤其是在Ubuntu上默认启用的是`BASH`。但由于作者没有足够的时间和精力用`BASH`去改写脚本，我有足够的时间还不如来写这篇文档，让大家能更好的了解Greys的本质内容。
   
     我也希望有人能帮忙提供`BASH`的脚本，让Greys能应对更多复杂的环境。
     
1. **Greys必须使用在Sun JDK6+的版本么？**

   - **问：**
   
     我们公司的Java环境是Sun JDK5，是否能使用Greys？
   
   - **答：** 
   
     很遗憾抱歉的说，不行。
     
     Greys的原理和Btrace一样，依赖了JDK6+提供的`Instumentation`特性，所以必须要求目标的JDK环境是**JDK6及其以上的版本**。
     
     理论上Greys应该能在各种实现了SUN标准的各种JVM实现中运行，比如`JRockit`、`Zing`等，但我自己没有机会尝试，若有环境能进行测试，我将不胜感激。
     
     JRE中由于缺少tools.jar，所以无法直接运行Greys，需要稍作一些修改。同样的也没有需求要在JRE中运行Greys，我这里也偷个懒，留给其他有需要的人来实现吧。
   


