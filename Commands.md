# 命令详细用法

## 一些约定

### 帮助信息说明

帮助文档分成`Useage`、`Options`、`Example`三个区域，分别是"用途说明"、“参数列表”、“实际例子”

```
ga?>help monitor 

Useage of monitor :

	-[c:] class-pattern method-pattern 
	Buried point method for monitoring the operation.


Options :

          [c:] : the cycle of output
   class-pattern : regex match of classpath.classname
  method-pattern : regex match of methodname

ga?>
```

### 参数选项说明

* `[]`中的参数为选填项，比如`[d]`，意思是该命令可接受一个名称为d的选填参数，且不用参数值。

* `[:]`中的参数则为选填，但有值的参数，比如`[c:]`

* `class-pattern`/`method-pattern`，这两个参数为隐性参数，即在输入的时候不需要特意声明参数。**class-pattern**为`类路径.类名称`的表达式匹配，**method-pattern**则为方法名的表达式匹配。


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
```

* 若想继续使用正则表达式匹配，需要显式`-E`参数激活

  ```shell
sc -E com\.apache\.commons\.lang\.StringUtils
```
#### 影响命令

所有需要模式匹配的命令都支持参数`-E`，他们分别是：`sc`、`sm`、`jstack`、`monitor`、`watch`、`tt`、`profiler`


## **help**

进入Greys的欢迎界面后，所有命令都可以通过`help`获取帮助。此时你直接输入一个help，Greys则会返回所有命令的大概用途介绍

```
ga?>help

Usage for Greys : 

       sc : Search all have been loaded by the JVM class.
       sm : Search all have been class method JVM loading.
       js : Let Greys use the JavaScript enhancement.
    watch : The call context information buried point observation methods.
  monitor : Buried point method for monitoring the operation.
 profiler : The call stack output buried point method for rendering path of.
   jstack : The call stack output buried point method in each thread.
     quit : Quit the Greys console.
  version : Output the target's greys version
       tt : TimeTunnel the method call.
 shutdown : Shutdown the greys's RMI service, and exit the console.
     help : List of the Greys command list.

ga?>
```

help命令同时也支持对其他命令的一个解释说明，比如我们键入`help watch`，返回信息

```
ga?>help watch

Useage of watch :

	-[bfes] class-pattern method-pattern express 
	The call context information buried point observation methods.


Options :

           [b] : is watch on before
           [f] : is watch on finish
           [e] : is watch on exception
           [s] : is watch on success
   class-pattern : regex match of classpath.classname
  method-pattern : regex match of methodname
       express : ognl expression, write by OGNL.
                  
                 For example
                     : params[0]
                     : params[0]+params[1]
                     : returnObj
                     : throwExp
                     : target.targetThis.getClass()
                  
                 The structure of 'advice'
                     params[0..n] : the parameters of methods
                     returnObj    : the return object of methods
                     throwExp     : the throw exception of methods
                     target
                        \+- targetThis  : the object entity
                        \+- targetClass : the object's class

Example : 

     watch -b org.apache.commons.lang.StringUtils isEmpty params[0]
     watch -f org.apache.commons.lang.StringUtils isEmpty returnObj
     watch -bf *StringUtils isEmpty params[0]
     watch *StringUtils isEmpty params[0]

ga?>
```

`help`命令会是你第一个在Greys中使用的命令，也会是今后使用最频繁的命令之一，当你在使用的过程中有任何不熟悉的疑问，请直接`help`吧～

BTW：我的英语不怎么好，所以这里的解释我都尽量用baidu翻译过了，如果不是考虑软件可能用于非中文环境，我真想所有的提示文案都切换成中文的


## **sc**

“Search-Class”的简写，这个命令能搜索出所有已经加载到JVM中的Class信息，这个命令有两个参数`[S]`和`[d]`，

 * -S : 如果当前被搜索中的类是接口、普通类等，sc命令会将其下所有的子类全部搜素出来。默认无
 * -d : 输出当前类的详细信息，详细的信息会包括这个类所加载的原始文件来源、类的声明、加载的ClassLoader等详细信息，如果一个类被多个ClassLoader所加载，则会出现多次。

### 命令使用参考

`sc -Sd *ibatis*`

```
class info : com.ibatis.sqlmap.engine.config.ResultMapConfig
---------------------------------------------------------------
     code-source : /home/admin/project/.default/deploy/project.war/WEB-INF/lib/ibatis-x.x.x.xxx.jar
            name : com.ibatis.sqlmap.engine.config.ResultMapConfig
     isInterface : false
    isAnnotation : false
          isEnum : false
isAnonymousClass : false
         isArray : false
    isLocalClass : false
   isMemberClass : false
     isPrimitive : false
     isSynthetic : false
     simple-name : ResultMapConfig
        modifier : public
      annotation : 
      interfaces : 
     super-class : java.lang.Object
    class-loader : org.jboss.mx.loading.UnifiedClassLoader3@7d3598c3{ url=file:/home/admin/project/.default/deploy/project.war/ ,addedOrder=44}
                    `-->org.jboss.system.server.NoAnnotationURLClassLoader@42e020c9
                      `-->sun.misc.Launcher$AppClassLoader@4aad3ba4
                        `-->sun.misc.Launcher$ExtClassLoader@3326b249
```

## **sm**

“Search-Method”的简写，这个命令能搜索出所有已经加载了Class信息的方法信息，这个命令只有一个参数`d`。

### 命令使用参考

`sm -d *ibatis.*ResultMapConfig *`

```
ga?>sm -d *ibatis.*ResultMapConfig *
method info : com.ibatis.sqlmap.engine.config.ResultMapConfig->addResultMapping
---------------------------------------------------------------
 declaring-class : com.ibatis.sqlmap.engine.config.ResultMapConfig
        modifier : public
            name : addResultMapping
      annotation : 
     return-type : void
          params : java.lang.String
                  java.lang.String
                  java.lang.Integer
                  java.lang.Class
                  java.lang.String
                  java.lang.String
                  java.lang.String
                  java.lang.String
                  java.lang.String
                  java.lang.Object

method info : com.ibatis.sqlmap.engine.config.ResultMapConfig->addDiscriminatorSubMap
---------------------------------------------------------------
 declaring-class : com.ibatis.sqlmap.engine.config.ResultMapConfig
        modifier : public
            name : addDiscriminatorSubMap
      annotation : 
     return-type : void
          params : java.lang.Object
                  java.lang.String

method info : com.ibatis.sqlmap.engine.config.ResultMapConfig->setDiscriminator
---------------------------------------------------------------
 declaring-class : com.ibatis.sqlmap.engine.config.ResultMapConfig
        modifier : public
            name : setDiscriminator
      annotation : 
     return-type : void
          params : java.lang.String
                  java.lang.Integer
                  java.lang.Class
                  java.lang.String
                  java.lang.String
                  java.lang.Object

---------------------------------------------------------------
done. method result: match-class=1; match-method=3

ga?>
```

## **monitor**

对匹配`class-pattern`/`method-pattern`的类.方法的调用进行监控。

```
ga?>monitor -c 5 org.apache.commons.lang.StringUtils isBlank
---------------------------------------------------------------
done. probe:c-Cnt=5,m-Cnt=5
Press Ctrl+D to abort this job.
+---------------------+-------------------------------------+----------+-------+---------+------+------+-----------+
|           timestamp |                               class | behavior | total | success | fail |   rt | fail-rate |
+---------------------+-------------------------------------+----------+-------+---------+------+------+-----------+
| 2014-11-19 15:05:30 | org.apache.commons.lang.StringUtils |  isBlank |   156 |     156 |    0 | 0.01 |     0.00% |
+---------------------+-------------------------------------+----------+-------+---------+------+------+-----------+
```

`monitor`命令是介绍到的第一个非实时返回命令，实时返回命令是输入之后立即返回，而非实时返回的命令，则是不断的等待目标Java进程返回信息，直到用户输入`Ctrl+D`为止。服务端是以任务的形式在后台跑任务，植入的代码随着任务的中止而被不会被执行，所以任务关闭后，不会对原有性能产生太大影响，而且原则上，任何Greys的命令也不会引起任何原有业务逻辑的改变。

### 监控的维度说明
<table>
<tr>
<th>timestamp</th>
<th>class</th>
<th>behavior</th>
<th>total</th>
<th>fail</th>
<th>rt</th>
<th>fail-rate</th>
</tr>
<tr>
<th>时间戳</th>
<th>Java类</th>
<th>方法（构造方法、普通方法）</th>
<th>调用总量</th>
<th>失败总量</th>
<th>调用RT</th>
<th>失败率</th>
</tr>
</table>

### 参数说明

方法拥有一个命名参数`[c:]`，意思是统计周期（cycle of output），拥有一个整形的参数值

 * -c : 统计周期，默认值为120秒

## **javascript**

**PS：**由于JavaScript引擎rhino在和javassist配合的过程中存在严重漏洞，会导致JVM崩溃，[详细BUG](https://github.com/oldmanpushcart/greys-anatomy/issues/27) 所以在`1.5.4.0`版本之后将不会再支持`JavaScript`增强，非常遗憾。

Greys支持JavaScript脚本增强，允许像BTrace一样编写脚本来解决问题，可以在javascript脚本中进行if/for/switch/while等控制语句，不受限制，但相比BTrace而言拥有更多的限制范围。

### 限制内容

 1. 禁止改变原有逻辑，与watch等命令一样，重点保证的是监听和观察。
 1. 只允许在方法的before/success/exception/finish四个环节进行监听。

### 参数说明

 * -f : 输入的是脚本的绝对路径，比如`/tmp/test.js`，不建议输入相对路径，比如`./test.js`
 
### 四个关键函数声明

```
function before(p,o);    // 每次方法调用之前
function success(p,o);   // 每次方法调用成功之后
function exception(p,o); // 每次方法调用抛出异常之后
function finish(p,o);    // 每次方法调用完成（成功／失败均算完成）
```

### 参数`p`说明

参考watch命令的p格式

### 参数`o`说明

参数o只拥有两个方法，主要的工作还是输出对应的文本信息

```
o.print(java.lang.String);
o.println(java.lang.String);
```

## **profiler**

### 命令解释

命令能根据`rendering-class-pattern`/`rendering-method-pattern`所渲染的路径进行埋点，然后以`class-pattern`/`method-pattern`作为入口，渲染和统计整个调用链路上的所有性能开销和追踪调用链路。

### 参数说明

命令有以下参数

 * `rendering-class-pattern`：渲染类名匹配表达式
 * `rendering-method-pattern`：渲染方法名匹配表达式
 * `class-pattern`：入口类名表达式匹配
 * `method-pattern`：入口方法名表达式匹配
 * `[c:]`：cost，只有整体消耗cost(ms)的方法调用才会被输出，默认值`0`

### 注意事项

profiler能方便的帮助你定位和发现因RT高而导致的性能问题缺陷，但其本身对所经历过的类路径进行了大量的埋点，会导致无谓的性能开销，所以在问题分析完之后，建议对被分析的机器进行一次重启，尽量避免对线上性能造成开销。

### 使用例子

```
ga?>profiler -c 5 *ibatis.* * *ibatis.*SqlMapClientImpl openSession
rendering:   0%[                                                                                                    ]
rendering:  10%[##########                                                                                          ]
rendering:  20%[####################                                                                                ]
rendering:  30%[##############################                                                                      ]
rendering:  40%[########################################                                                            ]
rendering:  50%[##################################################                                                  ]
rendering:  60%[############################################################                                        ]
rendering:  70%[######################################################################                              ]
rendering:  80%[################################################################################                    ]
rendering:  90%[##########################################################################################          ]
rendering: 100%[####################################################################################################]

---------------------------------------------------------------
done. probe:c-Cnt=255,m-Cnt=1852
Press Ctrl+D to abort this job.

Thread Info:HSFBizProcessor-6-thread-48
0  - 
`---0 [1,708ms] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$openSession
    `---0 [1,708ms, 100%] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$openSession
        +---0 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapClientImpl$getDelegate
        +---0 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapExecutorDelegate$beginSessionScope
        |   +---0 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$getNextId
        |   `---0 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$<init>
        +---1,708 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapClient
        +---1,708 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapExecutor
        +---1,708 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapTxMgr
        +---1,708 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$<init>
        `---1,708 [0ms] - com.ibatis.sqlmap.engine.impl.SqlMapSessionImpl$open
            `---1,708 [0ms] - com.ibatis.sqlmap.engine.scope.SessionScope$setSqlMapTxMgr
```

是不是很眼熟，没错，在JProfiler等收费软件中你曾经见识类似的功能，这里你将可以通过命令就能打印出指定调用路径。 友情提醒下，profiler在执行的过程中本身是会有一定的性能开销，在统计的报告中并未像jprofiler一样预先减去其自身的统计开销。所以这统计出来有些许的不准，渲染路径上调用的类、方法越多，性能偏差越大。但还是能让你看清一些事情的。

## **watch**

### 命令解释

`watch`命令能方便的让你观察到指定方法的调用情况。能观察到的范围为：`返回值`、`抛出异常`、`入参`，通过编写javascript表达式进行对应变量的查看。

### 参数说明

watch的参数比较多，主要是因为它能在4个不同的场景观察对象

 * `[b]`：在`before`环节观察
 * `[f]`：在`finish`环节观察
 * `[e]`：在`exception`环节观察
 * `[s]`：在`success`环节观察
 * `[S]`：参考`sc`命令的同名参数
 
watch同是需要输入3个隐性参数

 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式
 * `express`：观察表达式
 
这里重点要说明的是观察表达式，观察表达式的构成主要由OGNL表达式组成，所以你可以这样写`params[0]+"$"+params[1]`，只要是一个合法的OGNL表达式，都能被正常支持。

观察的维度也比较多，主要体现在参数`p`的数据结构上

```
The structure of 'advice'
    params[0..n] : the parameters of methods
    returnObj    : the return object of methods
    throwExp     : the throw exception of methods
    target
      \+- targetThis  : the object entity
      \+- targetClassName : the object's class
      \+- targetBehaviorName : the object's method class
```

 * `params[0..n]`：入参列表，有几个参数就有`n-1`个值，如果方法没有参数，则为`null`
 * `returnObj`：返回值，这个值只有在`f`或`s`的参数下才有效，其他场景为`null`，在`f`场景下，若方法返回值为`void`或抛出异常，则为`null`；在`s`场景下，若方法返回值为`void`，则为`null`
 * `throwExp`：抛出异常，只有在`f`或`e`参数下有效，而且只有方法真正抛出异常情况下有值，其他情况下为`null`
 * `target.targetThis`：当前执行类的引用，同普通java中的`this`
 * `targetClassName`：当前执行类的类名称（含包路径）
 * `targetBehaviorName`：当前执行动作名称，动作，包含构造函数和普通方法。构造函数分普通构造函数`<init>`和静态构造函数`<cinit>`

### 使用例子

```
ga?>watch -b .*StringUtils isBlank params[0]
---------------------------------------------------------------
done. probe:c-Cnt=18,m-Cnt=14
Press Ctrl+D to abort this job.
vsp
setConsumerIp~S
queryLogisticsOrderById~LLL
null
lcdb05
null
lcdb05
abort it.
ga?>
```


## **tt**

### 命令解释

`tt`命令的全称是`TimeTunnel`，时间隧道。在星际穿越中，男主进入黑洞后，被保护进入了超立方体，在五纬空间中时间成为了一个可衡量的指标。`tt`可以看成是拥有了时间维度的`watch`命令。

### 参数说明

 * `[t]`：记录下`class-pattern`.`method-pattern`所匹配到的方法调用
 * `[l]`：列出在时空隧道中的所有方法调用记录
 * `[d]`：删除指定的时间片段，需要配合`[i:]`参数适用
 * `[D]`：清空时空隧道
 * `[i:]`：指定调用记录，若单独使用时，则会输出指定时间片段内的方法调用信息。一般与`[d]`、`[w:]`命令共同使用
 * `[w:]`：查看当前时间片段下的方法调用，其所承载的是一个ognl表达式，表达式的拼接内容同`watch`命令中的`p`参数
 * `[S]`：参考`sc`命令的同名参数
 
     ```
The structure of 'advice'
    params[0..n] : the parameters of methods
    returnObj    : the return object of methods
    throwExp     : the throw exception of methods
    target
       \+- targetThis  : the object entity
       \+- targetClassName : the object's class
       \+- targetBehaviorName : the object's class
```

 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式

### 注意事项

 * 首先需要声明的是，这里的时间隧道并不是真正意义上的时间片段，所以他也不可能100%的保存现场信息，遇到引用的情况，一样会被修改掉存放在时空隧道中的值（因为时空隧道中存放的是对象的引用）。
 * 时空隧道占用的是Heap空间，所以不要随便往隧道中扔东西，如果仍入的时间片段太多，会引起不必要的GC。

### 使用例子

 * 记录时间片段
 
```
ga?>tt -t *StringUtils isBlank

---------------------------------------------------------------
done. probe:c-Cnt=18,m-Cnt=14
Press Ctrl+D to abort this job.
+--------+--------------------+--------+--------+---------------+------------------------------+------------------------------+
|   INDEX|           TIMESTAMP|  IS-RET|  IS-EXP|         OBJECT|                         CLASS|                        METHOD|
+--------+--------------------+--------+--------+---------------+------------------------------+------------------------------+
|2394    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2395    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2396    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2397    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2398    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2399    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2400    |2014-11-20 01:12:45 |true    |false   |NULL           |StringUtils                   |isBlank                       |
abort it.
ga?>

```
 
 * 查看某个时间片段下的方法调用信息
 
```
ga?>tt -i 2395
+--------------------+--------------------------------------------------+
|             INDEX: |2395                                              |
|        GMT-CREATE: |2014-11-20 01:12:45                               |
|         IS-RETURN: |true                                              |
|      IS-EXCEPTION: |false                                             |
|            OBJECT: |NULL                                              |
|             CLASS: |org.apache.commons.lang.StringUtils               |
|            METHOD: |isBlank                                           |
+--------------------+--------------------------------------------------+

PARAMETERS[0]:
setConsumerIp~S

RETURN-OBJ:
false


ga?>
```

 * 列出时间隧道中所有的时间片段

```
ga?>tt -l
+--------+--------------------+--------+--------+---------------+------------------------------+------------------------------+
|   INDEX|           TIMESTAMP|  IS-RET|  IS-EXP|         OBJECT|                         CLASS|                        METHOD|
+--------+--------------------+--------+--------+---------------+------------------------------+------------------------------+
|2401    |2014-11-20 01:14:05 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2402    |2014-11-20 01:14:05 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2403    |2014-11-20 01:14:05 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2404    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2405    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2406    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2407    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2408    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2409    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
|2410    |2014-11-20 01:14:10 |true    |false   |NULL           |StringUtils                   |isBlank                       |
+--------+--------------------+--------+--------+---------------+------------------------------+------------------------------+

ga?>
``` 
 

## **jstack**

### 命令解释

很多时候我们都知道一个方法被执行，但这个方法被执行的路径非常多。或者你根本就不知道这个方法是从那里被执行了，正在郁闷，正在彷徨。此时你需要的是jstack命令。

### 参数说明

 * `[S]`：参考`sc`命令的同名参数
 * `class-pattern`：类匹配表达式
 * `method-pattern`：方法匹配表达式

### 使用例子

```
ga?>jstack *StringUtils isBlank

---------------------------------------------------------------
done. probe:c-Cnt=18,m-Cnt=14
Press Ctrl+D to abort this job.
Thread Info:HSFBizProcessor-6-thread-49
    at com.taobao.common.sentinel.hsf.util.common.StringUtils.isBlank(StringUtils.java:-1)
    at com.taobao.common.sentinel.hsf.manager.HsfSphManager.verify(HsfSphManager.java:244)
    at com.taobao.common.sentinel.hsf.manager.HsfSphManager.verifybySentinel(HsfSphManager.java:124)
    at com.taobao.hsf.remoting.provider.ProviderProcessor.handleRequest0(ProviderProcessor.java:426)
    at com.taobao.hsf.remoting.provider.ProviderProcessor.handleRequest(ProviderProcessor.java:218)
    at com.taobao.hsf.remoting.server.RPCServerHandler.handleRequest(RPCServerHandler.java:42)
    at com.taobao.hsf.remoting.server.RPCServerHandler.handleRequest(RPCServerHandler.java:20)
    at com.taobao.hsf.remoting.netty.server.NettyServerHandler$HandlerRunnable.run(NettyServerHandler.java:131)
    at java.util.concurrent.ThreadPoolExecutor$Worker.runTask(ThreadPoolExecutor.java:886)
    at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:908)
    at java.lang.Thread.run(Thread.java:662)

abort it.
ga?>
```

## **shutdown**

关闭Greys在目标Java所加载的RMI服务，所占用的端口将会被释放，同时，本地的Greys控制台也因为远程RMI关闭而主动退出。

## **quit**

这里说明下与`shutdown`命令的区别，`quit`命令仅仅是将客户端关闭，而不会将目标Java进程中的Greys'RMI关闭。所以如果仅仅是希望简单的推出Greys控制台，则使用`quit`命令足矣。

一旦Greys控制台退出，控制台所绑定的Session将会被关闭，Session上所有存活的Jobs也都会被kill掉并释放。

## **version**

这估计是最好理解的一个命令了，输出当前Greys的版本号，这里输出的版本号不是Client的版本，而是当前加载到目标Java进程中的Greys版本。