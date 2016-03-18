-vmargs  
-Xms1024m  
-Xmx1024m  
-Xmn256m      //新生代大小 适当调整新生代大小，在young gc的时候尽量回收垃圾，避免放入持久代  
-Duser.language=en  
-XX:PermSize=64M  
-XX:MaxPermSize=128M   
-XX:DisableExplicitGC    //禁用显示调用system.gc   
  
####回收算法  
新生代基于拷贝算法垃圾回收，扫描出存活对象并放入surive区。  
新生代采用空闲指针的方式来控制GC触发，指针保持最后一个分配的对象在新生代区间的位置。  
当有新的对象要分配内存时，用于检查空间是否足够，不够就触发GC。  
当连续分配对象时，对象会逐渐从eden到survivor，最后到旧生代，  
新生代 minor gc  比较频繁   
执行minor gc之前会检查年老代的连续空间是否大于下新生代对象总和，  
-XX:+UseSerialGC  串行回收，适合于单核新生代比较小，对停顿时间要求不高 client模式默认实现  
-XX:ParallelGCThreads=4 并行回收   适合多核，对停顿时间要求较高  server模式默认的方法  
  
年老代  
标记算法  并行标记清除算法  Concurrent Mark and Sweep  
扫描出活的，然后回收未被标记的对象 回收后对空间进行合并或者留到下次合并，减少内存碎片  
old比例不足会触发full gc   
  
命令行窗口：  
jps 看一下java 进程id，分辨一下哪个是eclipse进程。像我目前就开了三个java应用，2092显然是我的eclipse进程。  
M:\>jps  
5872 Bootstrap  //tomcat  
5236 Jps  
2092  //eclipse  
  
再使用jstat命令  
M:\>jstat -gcutil 2092 1000  
  S0     S1     E      O      P     YGC     YGCT    FGC    FGCT     GCT  
27.20   0.00  88.50  30.01  60.79    106    3.681    61   33.571   37.253  
27.20   0.00  88.50  30.01  60.79    106    3.681    61   33.571   37.253  
27.20   0.00  88.50  30.01  60.79    106    3.681    61   33.571   37.253  
  
jstat -gcutil java进程id 刷新时间(ms)  
  
可以观察是什么原因导致的gc,显示的调用则也能很明显看出来。  
S0:surive0 S1:surive1 E:edgn  这三个是新生代  
O:old 老年代 P:永久区  
以上是空间占用百分比，其中每个空间满或即将满(根据vm参数)会导致gc。  
YGC:young gc次数 YGCT:young gc开销的时间  
  
FGC:full gc次数  
FGCT:full gc开销时间  GCT:所有gc开销时间   
   除了System.gc外，一下几种情况会触发fullgc  
   1方法区内存不足时（Max PermGen space）会触发Full Gc  
   2堆里面的老年代空间不足时(Max heap space)，担保不允许失败的时候。  
   3CMS GC在垃圾回收的时候，当对象从Eden进入幸存区，幸存区空间不足，需要放入老年代，而老年带空间也不足的时候发生。  
  
    4MinorGc时统计到老年代空间小于新生代时。  
虚拟机给每个对象定义了一个对象年龄（Age）计数器。如果对象在 Eden 出生并经过第一次 Minor GC 后仍然存活，并且能被 Survivor 容纳的话，将被移动到 Survivor 空间中，并将对象年龄设为 1。对象在 Survivor 区中每熬过一次 Minor GC，年龄就增加 1 岁，当它的年龄增加到一定程度（默认为 15 岁）时，就会被晋升到老年代中。对象晋升老年代的年龄阈值，可以通过参数 -XX:MaxTenuringThreshold 来设置。   
  
怎么判断对象还活着？  
	引用计数法  解决不了循环引用问题  
	根搜索算法    
  
classLoader机制  
	parent 委派机制  组合实现  
	tomcat 服务器类的加载器就没有采用双亲加载机制    
  
	bootstrap classloader  加载%JAVA_HOME%/jre/lib/rt.jar   
	extension classLoader %JAVA_HOME%/jre/lib/ext/下的类   
	application  classloader  
  
tomcat为什么要自定义classloader  
  
		bootstrap  
			|  
		application  
		    |  
		 Common  
         |    |  
	webapp   webapp  
	主要有2个目的，首先是要实现servlet规范中对类加载的要求，其次是实现不同web app的类隔离   
	  
	common classloader 加载对tomcat的类和web app的类都是可见的。通常来说，应用程序的类不应该放在这里。该加载器的加载路径是在$CATALINA_BASE/conf/catalina.properties文件里，通过common.loader属性来定义的，默认是：  
Text代码  收藏代码  
  
    common.loader=${catalina.base}/lib,${catalina.base}/lib/*.jar,${catalina.home}/lib,${catalina.home}/lib/*.jar    
  
   webappclassLoader 加载所有WEB-INF/classes里的类，以及WEB-INF/lib里的jar   
     
   NIO  
     
 http://www.drdobbs.com/jvm/high-performance-io-with-java-nio/184406242?pgno=2  
  
NIO is reasonable for performance, and should use no more than #cores threads, multiplicated by the IO factor of your application, where the IO factor is the percentage of your app waiting for disk IO to complete.  
  
The reason is simple. When you have #cores worker, each worker is likely to be bound to a single cpu core and can unitilize it to its maximum. the more workers, the more context switches, and this is exactly what you don't want and why you use NIO in the first place.  
  
If the workers have to wait for IO, they could handle other requests, so use some more workers than cores for full cpu utilization.  
  
If you use threads, you get the following advantages:  
  
    you can store session information in ThreadLocals.  
    you don't have to manage the session information in other ways.  
