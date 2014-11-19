## 命令详细用法

### **help**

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

help命令会是你第一个在Greys中使用的命令，也会是今后使用最频繁的命令之一，当你在使用的过程中有任何不熟悉的疑问，请直接help吧～

BTW：我的英语不怎么好，所以这里的解释我都尽量用baidu翻译过了，如果不是考虑软件可能用于非中文环境，我真想所有的提示文案都切换成中文的

### **sc**

“Search-Class”的简写，这个命令能搜索出所有已经加载到JVM中的Class信息，这个命令有两个参数`s`和`d`，

 * -s : 如果当前被搜索中的类是接口、普通类等，sc命令会将其下所有的子类全部搜素出来。默认无
 * -d : 输出当前类的详细信息，详细的信息会包括这个类所加载的原始文件来源、类的声明、加载的ClassLoader等详细信息，如果一个类被多个ClassLoader所加载，则会出现多次。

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

### **sm**

### **monitor**

### **javascript**

### **profiler**

### **watch**

### **tt**

### **jstack**

### **shutdown**

### **quit**

### **version**