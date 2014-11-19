# 命令详细用法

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

	-[bfes] class-regex method-regex express 
	The call context information buried point observation methods.


Options :

           [b] : is watch on before
           [f] : is watch on finish
           [e] : is watch on exception
           [s] : is watch on success
   class-regex : regex match of classpath.classname
  method-regex : regex match of methodname
       express : expression, write by javascript. use 'p.' before express
                  
                 For example
                     : p.params[0]
                     : p.params[0]+p.params[1]
                     : p.returnObj
                     : p.throwExp
                     : p.target.targetThis.getClass()
                  
                 The structure of 'p'
                     p.
                     \+- params[0..n] : the parameters of methods
                     \+- returnObj    : the return object of methods
                     \+- throwExp     : the throw exception of methods
                     \+- target
                          \+- targetThis  : the object entity
                          \+- targetClass : the object's class

Example : 

     watch -b org\.apache\.commons\.lang\.StringUtils isEmpty p.params[0]
     watch -f org\.apache\.commons\.lang\.StringUtils isEmpty p.returnObj
     watch -bf .*StringUtils isEmpty p.params[0]
     watch .*StringUtils isEmpty p.params[0]

ga?>
```

`help`命令会是你第一个在Greys中使用的命令，也会是今后使用最频繁的命令之一，当你在使用的过程中有任何不熟悉的疑问，请直接`help`吧～

BTW：我的英语不怎么好，所以这里的解释我都尽量用baidu翻译过了，如果不是考虑软件可能用于非中文环境，我真想所有的提示文案都切换成中文的


### 格式说明

帮助文档分成`Useage`、`Options`、`Example`三个区域，分别是"用途说明"、“参数列表”、“实际例子”

```
ga?>help monitor 

Useage of monitor :

	-[c:] class-regex method-regex 
	Buried point method for monitoring the operation.


Options :

          [c:] : the cycle of output
   class-regex : regex match of classpath.classname
  method-regex : regex match of methodname

ga?>
```

### Options 说明

   * `[]`中的参数为选填项，比如`[d]`，意思是该命令可接受一个名称为d的选填参数，且不用参数值。
   * `[:]`中的参数则为选填，但有值的参数，比如`[c:]`
   * `class-regex`/`method-regex`，这两个参数为隐性参数，即在输入的时候不需要特意声明参数。**class-regex**为`类路径.类名称`的正则表达式匹配，**method-regex**则为方法名的正则表达式匹配。


## **sc**

“Search-Class”的简写，这个命令能搜索出所有已经加载到JVM中的Class信息，这个命令有两个参数`[s]`和`[d]`，

 * -s : 如果当前被搜索中的类是接口、普通类等，sc命令会将其下所有的子类全部搜素出来。默认无
 * -d : 输出当前类的详细信息，详细的信息会包括这个类所加载的原始文件来源、类的声明、加载的ClassLoader等详细信息，如果一个类被多个ClassLoader所加载，则会出现多次。

### 命令使用参考

`sc -sd .*ibatis.*`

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

`sm -d .*ibatis.*ResultMapConfig .*`

```
ga?>sm -d .*ibatis.*ResultMapConfig .*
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

对匹配`class-regex`/`method-regex`的类.方法的调用进行监控。

```
ga?>monitor -c 5 org\.apache\.commons\.lang\.StringUtils isBlank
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

### 监控的纬度说明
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
### 参数说明
### 注意事项
### 使用例子

```
ga?>profiler -c 5 .*ibatis.* .* .*ibatis.*SqlMapClientImpl openSession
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

## **watch**

### 命令解释
### 参数说明
### 注意事项
### 使用例子

## **tt**

### 命令解释
### 参数说明
### 注意事项
### 使用例子

## **jstack**

### 命令解释
### 参数说明
### 注意事项
### 使用例子

## **shutdown**

### 命令解释
### 参数说明
### 注意事项
### 使用例子

## **quit**

### 命令解释
### 参数说明
### 注意事项
### 使用例子

## **version**

### 命令解释
### 参数说明
### 注意事项
### 使用例子