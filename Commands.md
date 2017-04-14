# 命令详细用法

## 一些约定

### 帮助信息说明

帮助文档分成**Useage**、**Options**、**Example**三个区域，分别是**用途说明**、**参数列表**、**实际例子**

```
ga?>help sessioncc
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

### 参数选项说明

* `[]`中的参数为选填项，比如`[d]`，意思是该命令可接受一个名称为d的选填参数，且不用参数值。

* `[:]`中的参数则为选填，但有值的参数，比如`[c:]`

* `class-pattern`／`method-pattern`，这两个参数为隐性参数，即在输入的时候不需要特意声明参数。`class-pattern`为`类路径.类名称`的表达式匹配，`method-pattern`则为方法名的表达式匹配。


### 模式匹配说明

一些命令需要对类、方法进行模式匹配过滤，从`1.5.4.6`及其之后的版本之后，Greys默认支持`通配符`匹配，目前仅支持`*`和`?`两个通配符，正则表达式需要显式指定`-E`参数激活。

#### For Example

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
#### 影响命令

所有需要模式匹配的命令都支持参数`-E`，他们分别是：`sc`、`sm`、`stack`、`monitor`、`watch`、`tt`、`trace`


## **help**

进入Greys的欢迎界面后，所有命令都可以通过`help`获取帮助。此时你直接输入一个help，Greys则会返回所有命令的大概用途介绍

```
ga?>help
+----------+----------------------------------------------------------------------+
|       sc | Search all the classes loaded by JVM                                 |
+----------+----------------------------------------------------------------------+
|       sm | Search the method of classes loaded by JVM                           |
+----------+----------------------------------------------------------------------+
|  monitor | Monitor the execution of specified Class and its method              |
+----------+----------------------------------------------------------------------+
|    watch | Display the details of specified class and method                    |
+----------+----------------------------------------------------------------------+
|       tt | Time Tunnel                                                          |
+----------+----------------------------------------------------------------------+
|    stack | Display the stack trace of specified class and method                |
+----------+----------------------------------------------------------------------+
|   ptrace | Display the detailed thread path stack of specified class and method |
+----------+----------------------------------------------------------------------+
|    trace | Display the detailed thread stack of specified class and method      |
+----------+----------------------------------------------------------------------+
|   groovy | Enhanced Groovy                                                      |
+----------+----------------------------------------------------------------------+
|  session | Display current session information                                  |
+----------+----------------------------------------------------------------------+
|     quit | Quit Greys console                                                   |
+----------+----------------------------------------------------------------------+
|  version | Display Greys version                                                |
+----------+----------------------------------------------------------------------+
|      jvm | Display the target JVM information                                   |
+----------+----------------------------------------------------------------------+
|    reset | Reset all the enhanced classes                                       |
+----------+----------------------------------------------------------------------+
| shutdown | Shut down Greys server and exit the console                          |
+----------+----------------------------------------------------------------------+
|     help | Display Greys Help                                                   |
+----------+----------------------------------------------------------------------+
Affect(row-cnt:1) cost in 18 ms.
```

help命令同时也支持对其他命令的一个解释说明，比如我们键入`help watch`，返回信息

```
ga?>help watch
+---------+---------------------------------------------------------------------------------------+
|   USAGE | -[bfesx:En:] class-pattern method-pattern express condition-express                   |
|         | Display the details of specified class and method                                     |
+---------+---------------------------------------------------------------------------------------+
| OPTIONS |               [b] : Watch before invocation                                           |
|         |               [f] : Watch after invocation                                            |
|         |               [e] : Watch after throw exception                                       |
|         |               [s] : Watch after successful invocation                                 |
|         |              [x:] : Expand level of object (0 by default)                             |
|         |               [E] : Enable regular expression to match (wildcard matching by default) |
|         |              [n:] : Threshold of execution times                                      |
|         |     class-pattern : Path and classname of Pattern Matching                            |
|         |    method-pattern : Method of Pattern Matching                                        |
|         |           express : express, write by groovy.                                         |
|         |                     For example                                                       |
|         |                         params[0]                                                     |
|         |                         params[0]+params[1]                                           |
|         |                         returnObj                                                     |
|         |                         throwExp                                                      |
|         |                         target                                                        |
|         |                         clazz                                                         |
|         |                         method                                                        |
|         |                                                                                       |
|         |                     The structure                                                     |
|         |                                                                                       |
|         |                               target : the object                                     |
|         |                                clazz : the object's class                             |
|         |                               method : the constructor or method                      |
|         |                         params[0..n] : the parameters of method                       |
|         |                            returnObj : the returned object of method                  |
|         |                             throwExp : the throw exception of method                  |
|         |                             isReturn : the method ended by return                     |
|         |                              isThrow : the method ended by throwing exception         |
|         | condition-express : Conditional expression by groovy                                  |
|         |                     For example                                                       |
|         |                                                                                       |
|         |                         TRUE  : 1==1                                                  |
|         |                         TRUE  : true                                                  |
|         |                         FALSE : false                                                 |
|         |                         TRUE  : params.length>=0                                      |
|         |                         FALSE : 1==2                                                  |
|         |                                                                                       |
|         |                     The structure                                                     |
|         |                                                                                       |
|         |                               target : the object                                     |
|         |                                clazz : the object's class                             |
|         |                               method : the constructor or method                      |
|         |                         params[0..n] : the parameters of method                       |
|         |                            returnObj : the returned object of method                  |
|         |                             throwExp : the throw exception of method                  |
|         |                             isReturn : the method ended by return                     |
|         |                              isThrow : the method ended by throwing exception         |
+---------+---------------------------------------------------------------------------------------+
| EXAMPLE | watch -Eb org\.apache\.commons\.lang\.StringUtils isBlank params[0]                   |
|         | watch -b org.apache.commons.lang.StringUtils isBlank params[0]                        |
|         | watch -f org.apache.commons.lang.StringUtils isBlank returnObj                        |
|         | watch -bf *StringUtils isBlank params[0]                                              |
|         | watch *StringUtils isBlank params[0]                                                  |
|         | watch *StringUtils isBlank params[0] params[0].length==1                              |
+---------+---------------------------------------------------------------------------------------+
Affect(row-cnt:1) cost in 21 ms.
```

`help`命令会是你第一个在Greys中使用的命令，也会是今后使用最频繁的命令之一，当你在使用的过程中有任何不熟悉的疑问，请直接`help`吧～

BTW：我的英语不怎么好，所以这里的解释我都尽量用百度翻译过了，如果不是考虑软件可能用于非中文环境，我真想所有的提示文案都切换成中文的。

## **sc**

“Search-Class”的简写，这个命令能搜索出所有已经加载到JVM中的Class信息。

 * -d : 输出当前类的详细信息，详细的信息会包括这个类所加载的原始文件来源、类的声明、加载的ClassLoader等详细信息，如果一个类被多个ClassLoader所加载，则会出现多次。

### 命令使用参考

```
ga?>sc -Sd Address*
+------------------+---------------------------------------------------------------+
|       class-info | Address                                                       |
+------------------+---------------------------------------------------------------+
|      code-source | /Users/vlinux/temp/                                           |
+------------------+---------------------------------------------------------------+
|             name | Address                                                       |
+------------------+---------------------------------------------------------------+
|      isInterface | false                                                         |
+------------------+---------------------------------------------------------------+
|     isAnnotation | false                                                         |
+------------------+---------------------------------------------------------------+
|           isEnum | false                                                         |
+------------------+---------------------------------------------------------------+
| isAnonymousClass | false                                                         |
+------------------+---------------------------------------------------------------+
|          isArray | false                                                         |
+------------------+---------------------------------------------------------------+
|     isLocalClass | false                                                         |
+------------------+---------------------------------------------------------------+
|    isMemberClass | false                                                         |
+------------------+---------------------------------------------------------------+
|      isPrimitive | false                                                         |
+------------------+---------------------------------------------------------------+
|      isSynthetic | false                                                         |
+------------------+---------------------------------------------------------------+
|      simple-name | Address                                                       |
+------------------+---------------------------------------------------------------+
|         modifier |                                                               |
+------------------+---------------------------------------------------------------+
|       annotation |                                                               |
+------------------+---------------------------------------------------------------+
|       interfaces |                                                               |
+------------------+---------------------------------------------------------------+
|      super-class | java.lang.Object                                              |
+------------------+---------------------------------------------------------------+
|     class-loader | sun.misc.Launcher$AppClassLoader@4554617c                     |
|                  |   `-sun.misc.Launcher$ExtClassLoader@5cad8086                 |
+------------------+---------------------------------------------------------------+
|           fields | modifier : private                                            |
|                  |     type : int                                                |
|                  |     name : addressId                                          |
|                  |                                                               |
|                  | modifier : private                                            |
|                  |     type : java.lang.String                                   |
|                  |     name : addressName                                        |
|                  |                                                               |
|                  | modifier : private                                            |
|                  |     type : double                                             |
|                  |     name : avg                                                |
+------------------+---------------------------------------------------------------+

Affect(row-cnt:1) cost in 6 ms.
```

## **sm**

“Search-Method”的简写，这个命令能搜索出所有已经加载了Class信息的方法信息，这个命令只有一个参数`d`。

### 命令使用参考

```
ga?>sm -d Address *
+------------------+----------------------------------------------------+
|  declaring-class | Address                                            |
+------------------+----------------------------------------------------+
|      method-name | getAvg                                             |
+------------------+----------------------------------------------------+
|         modifier | public                                             |
+------------------+----------------------------------------------------+
|       annotation |                                                    |
+------------------+----------------------------------------------------+
|       parameters |                                                    |
+------------------+----------------------------------------------------+
|           return | double                                             |
+------------------+----------------------------------------------------+
|       exceptions |                                                    |
+------------------+----------------------------------------------------+

+------------------+----------------------------------------------------+
|  declaring-class | Address                                            |
+------------------+----------------------------------------------------+
|      method-name | getAddressId                                       |
+------------------+----------------------------------------------------+
|         modifier | public                                             |
+------------------+----------------------------------------------------+
|       annotation |                                                    |
+------------------+----------------------------------------------------+
|       parameters |                                                    |
+------------------+----------------------------------------------------+
|           return | int                                                |
+------------------+----------------------------------------------------+
|       exceptions |                                                    |
+------------------+----------------------------------------------------+

+------------------+----------------------------------------------------+
|  declaring-class | Address                                            |
+------------------+----------------------------------------------------+
|      method-name | getAddressName                                     |
+------------------+----------------------------------------------------+
|         modifier | public                                             |
+------------------+----------------------------------------------------+
|       annotation |                                                    |
+------------------+----------------------------------------------------+
|       parameters |                                                    |
+------------------+----------------------------------------------------+
|           return | java.lang.String                                   |
+------------------+----------------------------------------------------+
|       exceptions |                                                    |
+------------------+----------------------------------------------------+

Affect(row-cnt:3) cost in 3 ms.
```

## **monitor**

对匹配`class-pattern`／`method-pattern`的类.方法的调用进行监控。

`monitor`命令是介绍到的第一个非实时返回命令，实时返回命令是输入之后立即返回，而非实时返回的命令，则是不断的等待目标Java进程返回信息，直到用户输入`Ctrl+D`为止。服务端是以任务的形式在后台跑任务，植入的代码随着任务的中止而被不会被执行，所以任务关闭后，不会对原有性能产生太大影响，而且原则上，任何Greys的命令也不会引起任何原有业务逻辑的改变。

### 监控的维度说明
|timestamp|class|method|total|success|fail|rt|fail-rate|
|:---|:---|:---|:---|:---|:---|:---|:---|
|时间戳|Java类|方法（构造方法、普通方法）|调用次数|成功次数|失败次数|平均RT|失败率|

### 参数说明

方法拥有一个命名参数`[c:]`，意思是统计周期（cycle of output），拥有一个整形的参数值

 * -c : 统计周期，默认值为120秒

### 命令使用参考

```
ga?>monitor -c 5 *Test print*
Press Ctrl+D or Ctrl+X to abort.
Affect(class-cnt:1 , method-cnt:2) cost in 67 ms.
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| timestamp           | class     | method       | total | success | fail | rt   | fail-rate |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| 2015-06-16 22:28:41 | AgentTest | printAddress | 5     | 2       | 3    | 0.40 | 60.00%    |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| 2015-06-16 22:28:41 | AgentTest | print        | 5     | 5       | 0    | 0.60 | 0.00%     |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+

+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| timestamp           | class     | method       | total | success | fail | rt   | fail-rate |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| 2015-06-16 22:28:46 | AgentTest | printAddress | 5     | 3       | 2    | 0.40 | 40.00%    |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
| 2015-06-16 22:28:46 | AgentTest | print        | 5     | 5       | 0    | 0.60 | 0.00%     |
+---------------------+-----------+--------------+-------+---------+------+------+-----------+
```
## **trace**

### 命令解释

命令能主动搜索`class-pattern`／`method-pattern`所渲染的方法调用路径，渲染和统计整个调用链路上的所有性能开销和追踪调用链路。

### 参数说明

命令有以下参数

 * `class-pattern`：类名表达式匹配
 * `method-pattern`：方法名表达式匹配

### 注意事项

`trace`能方便的帮助你定位和发现因RT高而导致的性能问题缺陷，但其每次只能跟踪一级方法的调用链路，目前暂时没有精力去解决往下几个层级的调用。如果真有需求可以Issues我。

### 使用例子

```
ga?>trace *Test printAddress
Press Ctrl+D or Ctrl+X to abort.
Affect(class-cnt:1 , method-cnt:1) cost in 48 ms.
`---Tracing...
    `---[10,1ms]AgentTest:printAddress()
        +---[10,5ms]Address:getAddressId()
        +---[10,3ms]java.lang.RuntimeException:<init>()
        `---[10,1ms]throw:java.lang.RuntimeException()
```

- 是不是很眼熟，没错，在JProfiler等收费软件中你曾经见识类似的功能，这里你将可以通过命令就能打印出指定调用路径。 友情提醒下，`trace`在执行的过程中本身是会有一定的性能开销，在统计的报告中并未像jprofiler一样预先减去其自身的统计开销。所以这统计出来有些许的不准，渲染路径上调用的类、方法越多，性能偏差越大。但还是能让你看清一些事情的。

- [10,1ms]的含义，`10`所代表的含义是：当前节点的整体耗时；`1`的含义是：当前节点在当前步骤的耗时；两者之间用逗号分割，单位为毫秒。

## **ptrace**

### 命令解释

命令为`trace`命令的强化版，通过指定渲染路径来完成对方法执行路径的渲染过程

命令能主动搜索`tracing-path-pattern`所渲染的路径，渲染和统计整个调用链路上的所有性能开销和追踪调用链路。

### 参数说明

命令有以下参数

 * `class-pattern`：类名表达式匹配
 * `method-pattern`：方法名表达式匹配
 * `tracing-path-pattern`：渲染路径表达式匹配
 * `condition-express`：渲染条件表达式
 * `[t]`：记录下渲染路径上所有方法的入参与返回值，记录下的返回值可以与`tt`命令联动

### 使用例子

```
ga?>ptrace *Test printAddress com.alibaba* -t
Press Ctrl+D to abort.
Affect(class-cnt:4 , method-cnt:18) cost in 201 ms.
`---pTracing for : thread_name="main" thread_id=0x1;is_daemon=false;priority=5;process=21296;
    `---[21,21ms] com.alibaba.AgentTest:printAddress(); index=1011;
        +---[0,0ms] com.alibaba.Address:getAddressId(); index=1008;
        +---[21,21ms] com.alibaba.AgentTest:print$1(); index=1010;
        |   +---[21,21ms] com.alibaba.AgentTest:printThrowException(); index=1009;
        |   |   `---[21,0ms] throw:java.lang.RuntimeException
        |   `---[21,0ms] throw:java.lang.RuntimeException
        `---[21,0ms] throw:java.lang.RuntimeException
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
|    INDEX | PROCESS-ID |            TIMESTAMP |   COST(ms) |   IS-RET |   IS-EXP |          OBJECT |                          CLASS |                         METHOD |
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
|     1008 |      21296 |  2015-10-06 16:15:45 |          0 |     true |    false |      0x74bfdd66 |                        Address |                   getAddressId |
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
|     1009 |      21296 |  2015-10-06 16:15:45 |         21 |    false |     true |       0x6646153 |                      AgentTest |            printThrowException |
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
|     1010 |      21296 |  2015-10-06 16:15:45 |         21 |    false |     true |       0x6646153 |                      AgentTest |                        print$1 |
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
|     1011 |      21296 |  2015-10-06 16:15:45 |         21 |    false |     true |       0x6646153 |                      AgentTest |                   printAddress |
+----------+------------+----------------------+------------+----------+----------+-----------------+--------------------------------+--------------------------------+
```

## **watch**

### 命令解释

`watch`命令能方便的让你观察到指定方法的调用情况。能观察到的范围为：`返回值`、`抛出异常`、`入参`，通过编写groovy表达式进行对应变量的查看。

### 参数说明

watch的参数比较多，主要是因为它能在4个不同的场景观察对象

 * `[b]`：在**方法调用之前**观察
 * `[e]`：在**方法抛出异常之后**环节观察
 * `[s]`：在**方法正常返回之后**环节观察
 * `[f]`：在**方法结束之后**(正常返回和异常返回)环节观察
 
watch同是需要输入3个隐性参数

 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式
 * `express`：观察表达式
 
   这里重点要说明的是观察表达式，观察表达式的构成主要由groovy表达式组成，所以你可以这样写`'""+params[0]+"\$"+target'`，只要是一个合法的groovy表达式，都能被正常支持。

   观察的维度也比较多，主要体现在参数`advice`的数据结构上。`Advice`参数最主要是封装了通知节点的所有信息。参考[重要类结构](Getting-Start/#重要类结构)中关于该节点的描述。

### 使用例子

```
ga?>watch -b *Test printAddress params[0]
Press Ctrl+D or Ctrl+X to abort.
Affect(class-cnt:1 , method-cnt:1) cost in 56 ms.
Address@12468a38
```

这里需要说明的一个参数叫`x`，这个参数决定了输出的结果的层级遍历输出对象，当加上这个参数之后，greys会将输出的对象按照指定层级进行剥开。

```
ga?>watch -b *Test printAddress params[0] -x 1
Press Ctrl+D or Ctrl+X to abort.
Affect(class-cnt:1 , method-cnt:1) cost in 43 ms.
@Address[
    addressId=@Integer[3082],
    addressName=@String[ADDRESS],
    avg=@Double[2.0],
]
```

## **tt**

### 命令解释

`tt`命令的全称是`TimeTunnel`，时间隧道。在电影《星际穿越》中，男主进入黑洞后，被保护进入了超立方体，在五纬空间中时间成为了一个可衡量的指标。`tt`可以看成是拥有了时间维度的`watch`命令。

### 参数说明

 * `[t]`：记录下`class-pattern`.`method-pattern`所匹配到的方法调用
 * `[p]`：对指定记录进行重放，一旦一个方法调用被tt记录下来之后，可以通过反复重放这次调用，协助你更好的排查问题。
 * `[l]`：列出在时空隧道中的所有方法调用记录
 * `[d]`：删除指定的时间片段，需要配合`[i:]`参数适用
 * `[D]`：清空时空隧道
 * `[i:]`：指定调用记录，若单独使用时，则会输出指定时间片段内的方法调用信息。一般与`[p]`、`[d]`、`[w:]`命令共同使用
 * `[w:]`：查看当前时间片段下的方法调用，其所承载的是一个groovy表达式，表达式的拼接内容同`watch`命令中的`p`参数
 * `[s:]`：搜索当前记录下的时间片段，过滤出符合搜索要求的时间片段集合。使用groovy表达式
 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式

### 注意事项

 * 首先需要声明的是，这里的时间隧道并不是真正意义上的时间片段，所以他也不可能100%的保存现场信息，遇到引用的情况，一样会被修改掉存放在时空隧道中的值（因为时空隧道中存放的是对象的引用）。
 * 时空隧道占用的是Heap空间，所以不要随便往隧道中扔东西，如果仍入的时间片段太多，会引起不必要的GC。

### 输出列说明

- `INDEX`：时间片段编号
- `TIMESTAMP`：时间戳
- `IS-RET`：是否正常返回结束
- `IS-EXP`：是否抛出异常结束
- `OBJECT`：对象hashCode
- `CLASS`：对象类名称
- `METHOD`：对象方法名称
  
  
### 使用例子

* 记录时间片段
 
  ```
  ga?>tt -t *Test print*
  Press Ctrl+D or Ctrl+X to abort.
  Affect(class-cnt:1 , method-cnt:2) cost in 54 ms.
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |    INDEX |            TIMESTAMP |   IS-RET |   IS-EXP |          OBJECT |                          CLASS |                         METHOD |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1000 |  2015-06-16 23:11:03 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1001 |  2015-06-16 23:11:03 |     true |    false |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1002 |  2015-06-16 23:11:04 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1003 |  2015-06-16 23:11:04 |    false |     true |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1004 |  2015-06-16 23:11:05 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1005 |  2015-06-16 23:11:05 |     true |    false |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1006 |  2015-06-16 23:11:06 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1007 |  2015-06-16 23:11:06 |    false |     true |      0x4206a205 |                      AgentTest |                   printAddress |
  ``` 
 
* 查看某个时间片段下的方法调用信息
 
  ```
  ga?>tt -i 1003
  +-----------------+------------------------------------------------------------------------------------------------------+
  |           INDEX | 1003                                                                                                 |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |      GMT-CREATE | 2015-06-16 23:11:04                                                                                  |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |          OBJECT | 0x4206a205                                                                                           |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |           CLASS | AgentTest                                                                                            |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |          METHOD | printAddress                                                                                         |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |       IS-RETURN | false                                                                                                |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |    IS-EXCEPTION | true                                                                                                 |
  +-----------------+------------------------------------------------------------------------------------------------------+
  |   PARAMETERS[0] | Address@3b16cdd6                                                                                     |
  +-----------------+------------------------------------------------------------------------------------------------------+
  | THROW-EXCEPTION | java.lang.RuntimeException: test                                                                     |
  |                 |     at AgentTest.printAddress(AgentTest.java:80)                                                     |
  |                 |     at AgentTest.<init>(AgentTest.java:66)                                                           |
  |                 |     at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)                         |
  |                 |     at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)  |
  |                 |     at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.j |
  |                 | ava:45)                                                                                              |
  |                 |     at java.lang.reflect.Constructor.newInstance(Constructor.java:408)                               |
  |                 |     at java.lang.Class.newInstance(Class.java:438)                                                   |
  |                 |     at AgentTest.main(AgentTest.java:112)                                                            |
  +-----------------+------------------------------------------------------------------------------------------------------+
  Affect(row-cnt:1) cost in 6 ms.
  ```

* 列出时间隧道中所有的时间片段

  ```
  ga?>tt -l
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |    INDEX |            TIMESTAMP |   IS-RET |   IS-EXP |          OBJECT |                          CLASS |                         METHOD |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1000 |  2015-06-16 23:11:03 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1001 |  2015-06-16 23:11:03 |     true |    false |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1002 |  2015-06-16 23:11:04 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1003 |  2015-06-16 23:11:04 |    false |     true |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1004 |  2015-06-16 23:11:05 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1005 |  2015-06-16 23:11:05 |     true |    false |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1006 |  2015-06-16 23:11:06 |     true |    false |      0x4206a205 |                      AgentTest |                          print |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  |     1007 |  2015-06-16 23:11:06 |    false |     true |      0x4206a205 |                      AgentTest |                   printAddress |
  +----------+----------------------+----------+----------+-----------------+--------------------------------+--------------------------------+
  Affect(row-cnt:8) cost in 6 ms.
  ``` 
 

## **stack**

### 命令解释

很多时候我们都知道一个方法被执行，但这个方法被执行的路径非常多。或者你根本就不知道这个方法是从那里被执行了，正在郁闷，正在彷徨。此时你需要的是jstack命令。

### 参数说明

 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式

### 使用例子

```
ga?>stack *Test printAddress
Press Ctrl+D or Ctrl+X to abort.
Affect(class-cnt:1 , method-cnt:1) cost in 51 ms.
Thread Info:main
    at com.github.ompc.greys.advisor.AdviceWeaver.methodOnBegin(AdviceWeaver.java:112)
    at sun.reflect.GeneratedMethodAccessor1.invoke(null:-1)
    at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
    at java.lang.reflect.Method.invoke(Method.java:483)
    at AgentTest.printAddress(AgentTest.java:-1)
    at AgentTest.<init>(AgentTest.java:66)
    at sun.reflect.NativeConstructorAccessorImpl.newInstance0(NativeConstructorAccessorImpl.java:-2)
    at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:62)
    at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
    at java.lang.reflect.Constructor.newInstance(Constructor.java:408)
    at java.lang.Class.newInstance(Class.java:438)
    at AgentTest.main(AgentTest.java:112)
```

## **groovy**

Greys支持groovy脚本增强，允许像BTrace一样编写脚本来解决问题，可以在groovy脚本中进行if/for/switch/while等控制语句，不受限制，但相比BTrace而言拥有更多的限制范围。

### 限制内容

 1. 禁止改变原有逻辑，与watch等命令一样，重点保证的是监听和观察。
 1. 只允许在方法的before/success/exception/finish四个环节进行监听。

### 参数说明

 * 需要说明的是，第三个输入参数是脚本的绝对路径，比如`/tmp/test.groovy`，不建议输入相对路径。
 
### 五个关键函数声明

```java
/**
 * 增强脚本监听器
 */
interface ScriptListener {

    /**
     * 脚本创建
     *
     * @param output 输出器
     */
    void create(Output output);

    /**
     * 脚本销毁
     *
     * @param output 输出器
     */
    void destroy(Output output);

    /**
     * 方法执行前
     *
     * @param output 输出器
     * @param advice 通知点
     */
    void before(Output output, Advice advice);

    /**
     * 方法正常返回
     *
     * @param output 输出器
     * @param advice 通知点
     */
    void afterReturning(Output output, Advice advice);

    /**
     * 方法异常返回
     *
     * @param output 输出器
     * @param advice 通知点
     */
    void afterThrowing(Output output, Advice advice);

}
```

### 参数`Advice`说明

`Advice`参数最主要是封装了通知节点的所有信息。参考[重要类结构](Getting-Start/#重要类结构)中关于该节点的描述。

### 参数`Output`说明

`Output`参数只拥有三个方法，主要的工作还是输出对应的文本信息

```java
/**
 * 输出器
 */
interface Output {

    /**
     * 输出字符串(不换行)
     *
     * @param string 待输出字符串
     * @return this
     */
    Output print(String string);

    /**
     * 输出字符串(换行)
     *
     * @param string 待输出字符串
     * @return this
     */
    Output println(String string);

    /**
     * 结束当前脚本
     *
     * @return this
     */
    Output finish();

}
```

## **jvm**

查看当前JVM的信息，无参数。

```
ga?>jvm
+--------------------+-----------------------------------------------------------------------------------------------------+
|           CATEGORY | INFO                                                                                                |
+--------------------+-----------------------------------------------------------------------------------------------------+
|            RUNTIME |              MACHINE-NAME : 25428@vlinux-air.local                                                  |
|                    |            JVM-START-TIME : 2015-06-16 22:12:20                                                     |
|                    |   MANAGEMENT-SPEC-VERSION : 1.2                                                                     |
|                    |                 SPEC-NAME : Java Virtual Machine Specification                                      |
|                    |               SPEC-VENDOR : Oracle Corporation                                                      |
|                    |              SPEC-VERSION : 1.8                                                                     |
|                    |                   VM-NAME : Java HotSpot(TM) 64-Bit Server VM                                       |
|                    |                 VM-VENDOR : Oracle Corporation                                                      |
|                    |                VM-VERSION : 25.25-b02                                                               |
|                    |           INPUT-ARGUMENTS : []                                                                      |
|                    |                CLASS-PATH : .                                                                       |
|                    |           BOOT-CLASS-PATH : /Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home/jre/li  |
|                    |                             b/resources.jar:/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Conte |
|                    |                             nts/Home/jre/lib/rt.jar:/Library/Java/JavaVirtualMachines/jdk1.8.0_25.j |
|                    |                             dk/Contents/Home/jre/lib/sunrsasign.jar:/Library/Java/JavaVirtualMachin |
|                    |                             es/jdk1.8.0_25.jdk/Contents/Home/jre/lib/jsse.jar:/Library/Java/JavaVir |
|                    |                             tualMachines/jdk1.8.0_25.jdk/Contents/Home/jre/lib/jce.jar:/Library/Jav |
|                    |                             a/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home/jre/lib/charsets.ja |
|                    |                             r:/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/Home/jre/l |
|                    |                             ib/jfr.jar:/Library/Java/JavaVirtualMachines/jdk1.8.0_25.jdk/Contents/H |
|                    |                             ome/jre/classes                                                         |
|                    |              LIBRARY-PATH : /Users/vlinux/Library/Java/Extensions:/Library/Java/Extensions:/Networ  |
|                    |                             k/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java |
|                    |                             :.                                                                      |
+--------------------+-----------------------------------------------------------------------------------------------------+
|      CLASS-LOADING |        LOADED-CLASS-COUNT : 3045                                                                    |
|                    |  TOTAL-LOADED-CLASS-COUNT : 3045                                                                    |
|                    |      UNLOADED-CLASS-COUNT : 0                                                                       |
|                    |                IS-VERBOSE : false                                                                   |
+--------------------+-----------------------------------------------------------------------------------------------------+
|        COMPILATION |                      NAME : HotSpot 64-Bit Tiered Compilers                                         |
|                    |        TOTAL-COMPILE-TIME : 8903(ms)                                                                |
+--------------------+-----------------------------------------------------------------------------------------------------+
| GARBAGE-COLLECTORS |               PS Scavenge : 4/40(ms)                                                                |
|                    |              [count/time]                                                                           |
|                    |              PS MarkSweep : 0/0(ms)                                                                 |
|                    |              [count/time]                                                                           |
+--------------------+-----------------------------------------------------------------------------------------------------+
|    MEMORY-MANAGERS |          CodeCacheManager : Code Cache                                                              |
|                    |         Metaspace Manager : Metaspace                                                               |
|                    |                             Compressed Class Space                                                  |
|                    |               PS Scavenge : PS Eden Space                                                           |
|                    |                             PS Survivor Space                                                       |
|                    |              PS MarkSweep : PS Eden Space                                                           |
|                    |                             PS Survivor Space                                                       |
|                    |                             PS Old Gen                                                              |
+--------------------+-----------------------------------------------------------------------------------------------------+
|             MEMORY |         HEAP-MEMORY-USAGE : 163053568/134217728/1908932608/54796080                                 |
|                    | [committed/init/max/used]                                                                           |
|                    |      NO-HEAP-MEMORY-USAGE : 32571392/2555904/-1/31757608                                            |
|                    | [committed/init/max/used]                                                                           |
|                    |    PENDING-FINALIZE-COUNT : 0                                                                       |
+--------------------+-----------------------------------------------------------------------------------------------------+
|   OPERATING-SYSTEM |                        OS : Mac OS X                                                                |
|                    |                      ARCH : x86_64                                                                  |
|                    |          PROCESSORS-COUNT : 4                                                                       |
|                    |              LOAD-AVERAGE : 2.50634765625                                                           |
|                    |                   VERSION : 10.10.3                                                                 |
+--------------------+-----------------------------------------------------------------------------------------------------+
|             THREAD |                     COUNT : 8                                                                       |
|                    |              DAEMON-COUNT : 7                                                                       |
|                    |                LIVE-COUNT : 9                                                                       |
|                    |             STARTED-COUNT : 19                                                                      |
+--------------------+-----------------------------------------------------------------------------------------------------+
Affect cost in 22 ms.
```

## **session**

会话命令是在1.6版本之后新增，整个命令的定位是维护好会话级的参数。目前可修改的就一个字符集。

### 参数说明

 * `[c]`：指定会话字符集

### 使用例子

- 直接查看会话信息

  ```
  ga?>session
  +------------+------------------+
  |   JAVA_PID | 25428            |
  +------------+------------------+
  | SESSION_ID | 4                |
  +------------+------------------+
  |   DURATION | 300000           |
  +------------+------------------+
  |    CHARSET | UTF-8            |
  +------------+------------------+
  |     PROMPT | ga?>             |
  +------------+------------------+
  |       FROM | /127.0.0.1:59910 |
  +------------+------------------+
  |         TO | /127.0.0.1:3658  |
  +------------+------------------+
  Affect(row-cnt:1) cost in 1 ms.
  ```

- 修改字符集

  ```
  ga?>session -c GBK
  change charset before[UTF-8] -> new[GBK]
  Affect(row-cnt:1) cost in 26 ms.
  ```


## **reset**

重置指定被Greys所增强的类。

## **shutdown**

命令执行后将会完成两件事：

- 关闭Greys在目标Java所加载的Socket服务，所占用的端口将会被释放，同时，本地的Greys控制台也因为远程Socket关闭而主动退出。

- 重置所有被Greys所增强的类。同`reset`命令

## **quit**

这里说明下与`shutdown`命令的区别，`quit`命令仅仅是将客户端关闭，而不会将目标Java进程中的与Greys的Server关闭。所以如果仅仅是希望简单的推出Greys控制台，则使用`quit`命令足矣。

一旦Greys控制台退出，控制台所绑定的Session将会被关闭，Session上所有存活的事务也都会被中止并释放。

## **version**

这估计是最好理解的一个命令了，输出当前Greys的版本号，这里输出的版本号不是Client的版本，而是当前加载到目标Java进程中的Greys版本。
