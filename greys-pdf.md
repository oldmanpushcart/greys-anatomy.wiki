![LOGO icon](https://raw.githubusercontent.com/oldmanpushcart/images/master/greys/greys-logo-readme.png)

>
线上系统为何经常出错？数据库为何屡遭黑手？业务调用为何频频失败？连环异常堆栈案，究竟是那次调用所为？
数百台服务器意外雪崩背后又隐藏着什么？是软件的扭曲还是硬件的沦丧？
走进科学带你了解Greys, Java线上问题诊断工具。

# 整体介绍

## 最新版本

### **VERSION :** 1.6.0.6

## 维护者

* [李夏驰](http://www.weibo.com/vlinux)
* [姜小逸又胖了](http://weibo.com/chengtd)

## 相关文档

* [关于软件](https://github.com/oldmanpushcart/greys-anatomy/wiki)
* [程序安装](https://github.com/oldmanpushcart/greys-anatomy/wiki/installing)
* [入门说明](https://github.com/oldmanpushcart/greys-anatomy/wiki/Getting-Start)
* [常见问题](https://github.com/oldmanpushcart/greys-anatomy/wiki/FAQ)
* [更新记事](https://github.com/oldmanpushcart/greys-anatomy/wiki/Chronicle)

## 程序安装：

- SH

  ```
  curl -sLk http://ompc.oss.aliyuncs.com/greys/install.sh|sh
  ```

## 版本号说明

`主版本`.`大版本`.`小版本`.`漏洞修复`

### 主版本

  这个版本更新说明程序架构体系进行了重大升级，比如之前的0.1版升级到1.0版本，整个软件的架构从单机版升级到了SOCKET多机版。并将Greys的性质进行的确定：Java版的HouseMD，但要比前辈们更强。

### 大版本

  程序的架构设计进行重大改造，但不影响用户对这款软件的定位。

### 小版本

  增加新的命令和功能

### 漏洞修复

  对现有版本进行漏洞修复和增强

### 版本升级说明  

- `主版本`、`大版本`、之间不做任何向下兼容的承诺，即`0.1`版本的Client不保证一定能正常访问`1.0`版本的Server。

- `小版本`不兼容的版本会在版本升级中指出

- `漏洞修复`保证向下兼容


# Greys的诞生

<table>
<tr>
<td><img src="https://raw.githubusercontent.com/oldmanpushcart/images/master/greys/greys-logo.png" title="LOGO" width="600px;"/></td>
<td>
<p>
很早的时候，我们使用BTrace排查问题，在感叹BTrace的强大之余，也曾好几次将线上系统折腾挂掉。2012年淘宝的聚石写了HouseMD，将常用的几个Btrace脚本整合在一起形成一个独立风格的应用，但其核心代码用的是Scala，我们没这方面的编程维护经验，所以只好艳羡HouseMD的才思敏捷而无法在其上增加功能。
</p>
<p><h3>于是乎，Greys诞生了。</h3></p>
</td>
</tr>
</table>

***PS：目前Greys仅支持Linux/Unix/Mac上的Java6+，Windows暂时无法支持***

Greys是一个java进程执行过程中的异常诊断工具。 在不中断程序执行的情况下轻松完成问题排查工作。

和HouseMD一样，Greys-Anatomy取名同名美剧“实习医生格蕾”，目的是向前辈致敬。代码编写的时候参考了BTrace和HouseMD两个前辈的思路。

## 目标群体

* 有时候突然一个问题反馈上来，需要入参才能完成定位，但恰恰没有任何日志。回去加上重新部署，一杯咖啡时间过去了，是不是很崩溃？

* 当你经过反复这样几次折腾之后变得聪明了，在自己的代码的所有入参和出参地方都加上`debug`日志，但这次问题似乎暴露在别人的代码中了...是不是很无奈？

* 突然遇到线上一个性能问题无法确定到底是哪个环节的耗时，只能反复抓`jstack`猜，还有没有办法可以好好的过日子啦？

遇到以上问题时，你就是我们这类工具的目标客户，此类工具能利用Java6的`Instrumentation`特性，动态增强你所指定的类，获取你想要到的信息。

> ## 我们的座右铭
> ### 让程序解决繁琐的事情

## 特性功能

### **交互方式**

* 命令行交互

### **内置功能**

* 查看加载类，方法信息
* 方法执行监控（调用量，成功失败率，响应时间）
* 方法执行数据观测（参数，返回结果，异常信息等）
* 方法执行数据记录
* 性能开销渲染
* 方法执行数据自定义观测（js脚本）
* 查看方法调用堆栈

### 软件特点

* 纯Java实现的开源项目
* 安装使用便捷，仅一个jar包
* 可无需重启JVM进行CT式诊断
* Groovy表达式展开变量，方便你查看入参、出参、异常、当前对象的各种属性细节
* 常用分析命令集成，`monitor`、`trace`等
* 观察变量的出入参
* 时间隧道，`tt`命令能以时间维度纪录下监控期内的每一次调用环境
* 多人并行协作

  基于C/S架构的任务模式甚至能让多人同时远程到同一进程上执行不同的指令、脚本，非常适合团队一起进行线上问题排查与跟踪。Greys采用纯Java编写并留有良好的扩展，如果你有需求，只要你会Java，就可以为你自己编写想要的功能。 Greys最有利的武器是他的Groovy表达式，能让你在感受到HouseMD集成功能便利的同时，也能发挥出自定义Btrace脚本的灵活。

  ![多人协作](https://raw.githubusercontent.com/oldmanpushcart/images/master/greys/greys-many-people-work-together.png)

    1. 应用管理员拥有JVM进程权限，由他来首先在目标JVM上启动Greys
    2. 技术专家A和B平时没有对应机器的权限，但只要网络能访问，他们可以通过指定ip:port直接访问目标机器的JVM进程，仿佛在本地一般

# Greys入门

## 启动Greys

### 参数说明

```
./greys <PID>[@IP:PORT]
```

* **PID：**目标Java进程ID（请确保执行当前执行命令的用户必须有足够的权限操作对应的Java进程）

* **IP：**目标服务器IP地址，当远程服务开启之后，其他人可以通过指定IP的形式加载到对应目标机器的Java进程中，从而实现远程协助。专门用于解决目标主机账号没有权限，但对方兄弟却非常需要你支援的时候。Greys允许多个用户同时访问，并且各自的命令不会相互干扰执行。

* **PORT：**目标服务器端口号，设计端口号的初心则是希望解决同台机器上存在多个Java进程需要被Greys分析的情况，默认的端口号是3658，如果不做区分则会引起端口冲突。

### 启动范例

* 如果不指定**IP**和**PORT**，默认是**127.0.0.1**和**3658**

  ```shell
  ./greys.sh 12345
  ```

  等价于
  
  ```shell
  ./greys.sh 12345@127.0.0.1
  ```

  等价于
  
  ```shell
  ./greys.sh 12356@127.0.0.1:3658
  ```

## TELNET的支持

Greys支持通过telnet来访问服务端，如果当你手头的机器没有安装Greys的客户端，你可以简单的通过telnet命令来进行访问。

```
telnet 10.232.12.113 3658
```

当然了，telnet命令和Greys自带的Console在使用友好度上还是有一定的差距，不过解决应急之需没有问题。

## 会话与任务

Greys是一个C/S架构的程序，所以当Client访问到Server时，Server会维护一个session（会话），以及session的心跳、超时机制。事务（Tx）机制则是建立在session的基础上，所有的命令交互都会创建一个事务，并且产生对应的队列进行输出缓冲。

事务伴随着命令的生命周期而存在，命令分两种：

- 立即返回

  立即返回的命令定义是：敲下命令后Server端立即返回最终结果，后续无持续反馈信息，释放Client对输入的锁定，重新开放让用户输入信息，比如**version**、**sc**、**sm**等。

- 等待中止

  等待中止的命令则是需要用户主动输入**Ctrl+D**完成的命令中止操作。命令执行后无法立即返回最终结果，而是不断的将中间产生的输出源源不断的输出到客户端中，这种命令比如**stack**、**monitor**等。

  当session关闭时，所有挂在session的事务也会立即被关闭。

## Groovy表达式

Greys相对于HouseMD、BTrace而言最灵活的地方就是在用表达式来灵活的支持不同的问题排查、分析场景。

一共有三个场景需要用到表达式。

1. 条件表达式
2. 观察表达式
3. 搜索表达式

在接下来的详细命令介绍中会重点提及这些表达式的使用。

### 特别提醒

因为在默认的Console实现上采用了JLine的原因，JLine对`!`当成了特殊字符来处理，所以在greys默认控制台的输入中，如果需要输入`!`的地方，需要替换成`\!`
  
例如
  
```
tt -t *Test print params[0]\!=null
```
  
但如果是telnet上去的，则不受此影响，你可以照常书写
  
```
tt -t *Test print params[0]!=null
```
  
### 表达式核心变量

从`1.6.0.6`版本开始，`trace`、`stack`、`tt`、`watch`命令都增加了匹配表达式支持，无论是匹配表达式也好、观察表达式也罢，他们核心判断变量都是围绕着一个greys中的通用通知对象`Advice`进行。

它的代码结构如下
  
```java
public class Advice {

    private final ClassLoader loader;
    private final Class<?> clazz;
    private final GaMethod method;
    private final Object target;
    private final Object[] params;
    private final Object returnObj;
    private final Throwable throwExp;
    private final boolean isBefore;
    private final boolean isThrow;
    private final boolean isReturn;
    
    // getter/setter  
}  
```

 
这里列一个表格来说明不同变量的含义
  
|变量名|变量解释|
|---|---|
|loader|本次调用类所在的ClassLoader|
|clazz|本次调用类的Class引用|
|method|本次调用方法反射引用|
|target|本次调用类的实例|
|params|本次调用参数列表，这是一个数组，如果方法是无参方法则为空数组|
|returnObj|本次调用返回的对象。当且仅当`isReturn==true`成立时候有效，表明方法调用是以正常返回的方式结束。如果当前方法无返回值`void`，则值为null|
|throwExp|本次调用抛出的异常。当且仅当`isThrow==true`成立时有效，表明方法调用是以抛出异常的方式结束。|
|isBefore|辅助判断标记，当前的通知节点有可能是在方法一开始就通知，此时`isBefore==true`成立，同时`isThrow==false`和`isReturn==false`，因为在方法刚开始时，还无法确定方法调用将会如何结束。|
|isThrow|辅助判断标记，当前的方法调用以抛异常的形式结束。|
|isReturn|辅助判断标记，当前的方法调用以正常返回的形式结束。|

所有变量都可以在表达式中直接使用，如果在表达式中编写了不符合Groovy脚本语法或者引入了不在表格中的变量，

- 对`条件表达式`、`检索表达式`而言，则一律当成`false`来处理

- 对`观察表达式`而言，则放弃当前方法调用的处理（不输出）

## JDK类支持

JDK的类默认由BootstrapClassLoader负责加载，由于Greys自己也适用了大量的JDK类，所以我不建议使用Greys直接对JDK相关类进行增强、代理。

默认而言，Greys会拒绝执行关于JDK类的操作命令。你需显式用`options`命令打开。

```
ga?>options unsafe true
+--------+--------------+-------------+
| NAME   | BEFORE-VALUE | AFTER-VALUE |
+--------+--------------+-------------+
| unsafe | false        | true        |
+--------+--------------+-------------+
Affect(row-cnt:1) cost in 4 ms.
ga?>
```
## 模式匹配

一些命令需要对类、方法进行模式匹配过滤，从`1.5.4.6`及其之后的版本之后，Greys默认支持`通配符`匹配，目前仅支持`*`和`?`两个通配符，正则表达式需要显式指定`-E`参数激活。

### 模式匹配举例

* 原`sc`命令的正则表达式匹配

  ```shell
  sc com\.apache\.commons\.lang\.StringUtils
  ```
  
* 在`1.5.4.6`及其之后的版本中将会默认使用通配符表达式

  ```shell
  sc com.apache.commons.lang.StringUtils
  sc *lang.StringUtils
  ```

* 若想继续使用正则表达式匹配，需要显式`-E`参数激活

  ```shell
  sc -E com\.apache\.commons\.lang\.StringUtils
  sc -E com\..*StringUtils
  ```
  
### 支持模式匹配的命令

所有需要模式匹配的命令都支持参数`-E`，他们分别是：`sc`、`sm`、`stack`、`monitor`、`watch`、`tt`、`trace`

# 命令详解

## <span id="command-list">命令清单</span>

|命令|说明|
|--:|:--|
|[help](#command-help)|查看命令的帮助文档，每个命令和参数都有很详细的说明|
|sc|查看JVM已加载的类信息|
|sm|查看已加载的方法信息|
|monitor|方法执行监控|
|trace|渲染方法内部调用路径，并输出方法路径上的每个节点上耗时|
|watch|方法执行数据观测|
|tt|方法执行数据的时空隧道，记录下指定方法每次调用的入参和返回信息，并能对这些不同的时间下调用进行观测|
|stack|输出当前方法被调用的调用路径|
|version|输出当前目标Java进程所加载的Greys版本号|
|quit|退出greys客户端|
|shutdown|关闭greys服务端|
|reset|重置增强类，将被greys增强过的类全部还原|
|jvm|查看当前JVM的信息|
|options|隐藏命令，控制greys的核心开关|

## 详细命令说明

### <span id="command-help">help命令</span>

`help`命令会是你第一个在Greys中使用的命令，也会是今后使用最频繁的命令之一，当你在使用的过程中有任何不熟悉的疑问，请直接`help`吧～

#### 查看命令清单

进入Greys的欢迎界面后，所有命令都可以通过`help`获取帮助。此时你直接输入一个help，Greys则会返回所有命令的大概用途介绍。

```
ga?>help
+----------+-----------------------------------------------------------------+
|       sc | Search all have been loaded by the JVM class.                   |
+----------+-----------------------------------------------------------------+
|       sm | Search all have been class method JVM loading.                  |
+----------+-----------------------------------------------------------------+
|  monitor | Buried point method for monitoring the operation.               |
+----------+-----------------------------------------------------------------+
|    watch | The call context information buried point observation methods.  |
+----------+-----------------------------------------------------------------+
|       tt | TimeTunnel the method call.                                     |
+----------+-----------------------------------------------------------------+
|    stack | The call stack output buried point method callback each thread. |
+----------+-----------------------------------------------------------------+
|    trace | The call stack output buried point method callback each thread. |
+----------+-----------------------------------------------------------------+
|   groovy | The groovy script enhance.                                      |
+----------+-----------------------------------------------------------------+
|  session | Show the session state.                                         |
+----------+-----------------------------------------------------------------+
|     quit | Quit the Greys console.                                         |
+----------+-----------------------------------------------------------------+
|  version | Output the target's greys version                               |
+----------+-----------------------------------------------------------------+
|      jvm | Show the target JVM info                                        |
+----------+-----------------------------------------------------------------+
|    reset | Reset all the enhancer class.                                   |
+----------+-----------------------------------------------------------------+
| shutdown | Shutdown the greys server, and exit the console.                |
+----------+-----------------------------------------------------------------+
|     help | List of the Greys command list.                                 |
+----------+-----------------------------------------------------------------+
Affect(row-cnt:1) cost in 14 ms.
ga?>
```

> *嗯，囋囋，我知道我的英文翻译很烂，就不用吐槽了。期望能有人能帮我重新打理英文的帮助界面和wiki，小生感激不尽！*

#### 查看命令详细帮助

help命令同时也支持对其他命令的一个解释说明，比如我们键入`help watch`，greys将会返回`watch`命令的所有参数解释、用法介绍等详细信息。

```
ga?>help watch
+---------+---------------------------------------------------------------------------------------------+
|   USAGE | -[bfesx:SEn:] class-pattern method-pattern express condition-express                        |
|         | The call context information buried point observation methods.                              |
+---------+---------------------------------------------------------------------------------------------+
| OPTIONS |               [b] : is watch on before                                                      |
|         |               [f] : is watch on finish                                                      |
|         |               [e] : is watch on exception                                                   |
|         |               [s] : is watch on success                                                     |
|         |              [x:] : expend level of object. Default level-0                                 |
|         |               [S] : including sub class                                                     |
|         |               [E] : enable the regex pattern matching                                       |
|         |              [n:] : number of limit                                                         |
|         |     class-pattern : pattern matching of classpath.classname                                 |
|         |    method-pattern : pattern matching of method name                                         |
|         |           express : express, write by groovy.                                               |
|         |                     For example                                                             |
|         |                         : params[0]                                                         |
|         |                         : params[0]+params[1]                                               |
|         |                         : returnObj                                                         |
|         |                         : throwExp                                                          |
|         |                         : target                                                            |
|         |                         : clazz                                                             |
|         |                         : method                                                            |
|         |                     The structure of 'advice'                                               |
|         |                               target : the object entity                                    |
|         |                                clazz : the object's class                                   |
|         |                               method : the constructor or method                            |
|         |                         params[0..n] : the parameters of methods                            |
|         |                            returnObj : the return object of methods                         |
|         |                             throwExp : the throw exception of methods                       |
|         |                             isReturn : the method finish by return                          |
|         |                              isThrow : the method finish by throw an exception              |
|         | condition-express : condition express, write by groovy                                      |
|         |                     For example                                                             |
|         |                         TRUE  : true                                                        |
|         |                         FALSE : false                                                       |
|         |                         TRUE  : params.length>=0The structure of 'advice' just like express |
+---------+---------------------------------------------------------------------------------------------+
| EXAMPLE | watch -Eb org\.apache\.commons\.lang\.StringUtils isBlank params[0]                         |
|         | watch -b org.apache.commons.lang.StringUtils isBlank params[0]                              |
|         | watch -f org.apache.commons.lang.StringUtils isBlank returnObj                              |
|         | watch -bf *StringUtils isBlank params[0]                                                    |
|         | watch *StringUtils isBlank params[0]                                                        |
|         | watch *StringUtils isBlank params[0] params[0].length==1                                    |
+---------+---------------------------------------------------------------------------------------------+
Affect(row-cnt:1) cost in 27 ms.
ga?>
```

#### 帮助信息组成

帮助文档分成**Useage**、**Options**、**Example**三个区域，分别是**用途说明**、**参数列表**、**实际例子**

```
ga?>help session
+---------+--------------------------------------+
|   USAGE | -[c:]                                |
|         | Show the session state.              |
+---------+--------------------------------------+
| OPTIONS | [c:] : change the charset of session |
+---------+--------------------------------------+
| EXAMPLE | session                              |
|         | session -c GBK                       |
|         | session -c UTF-8                     |
+---------+--------------------------------------+
Affect(row-cnt:1) cost in 6 ms.
ga?>
```
#### 参数选项说明

* `[]`中的参数为选填项，比如`[d]`，意思是该命令可接受一个名称为d的选填参数，且不用参数值。

* `[:]`中的参数则为选填，但有值的参数，比如`[c:]`

* `class-pattern`／`method-pattern`，这两个参数为隐性参数，即在输入的时候不需要特意声明参数。`class-pattern`为`类路径.类名称`的表达式匹配，`method-pattern`则为方法名的表达式匹配。

### <span id="command-sc">sc命令</span>

“Search-Class”的简写，这个命令能搜索出所有已经加载到JVM中的Class信息，这个命令有两个参数`[S]`和`[d]`，

 * `-S` : 如果当前被搜索中的类是接口、普通类等，sc命令会将其下所有的子类全部搜素出来。
 * `-d` : 输出当前类的详细信息，详细的信息会包括这个类所加载的原始文件来源、类的声明、加载的ClassLoader等详细信息，如果一个类被多个ClassLoader所加载，则会出现多次。



### sm

### monitor

### trace

### watch

### tt

### stack

### version

### quit

### shutdown

### reset

### jvm



