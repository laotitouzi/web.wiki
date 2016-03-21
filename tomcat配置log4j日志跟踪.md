# lib     
====       
    log4j.properties            
    log4j-1.2.17.jar            
    tomcat-juli-adapters.jar            
# bin      
===      
    tomcat-juli.jar            
            
# log4j.properties            
=============
log4j.rootLogger=info, CATALINA            
log4j.appender.CONSOLE=org.apache.log4j.ConsoleAppender             
log4j.appender.CONSOLE.layout=org.apache.log4j.PatternLayout             
log4j.appender.CONSOLE.layout.ConversionPattern=[%p]%t-%c-%m%n             
            
# Define all the appenders            
log4j.appender.CATALINA=org.apache.log4j.DailyRollingFileAppender            
log4j.appender.CATALINA.File=C:/work/logs/catalina.log            
log4j.appender.CATALINA.Append=true            
log4j.appender.CATALINA.Encoding=UTF-8            
# Roll-over the log once per day            
log4j.appender.CATALINA.DatePattern='.'yyyy-MM-dd'.log'            
log4j.appender.CATALINA.layout = org.apache.log4j.PatternLayout            
log4j.appender.CATALINA.layout.ConversionPattern = %d [%t] %-5p %c- %m%n            
log4j.logger.org.apache.catalina=INFO,CATALINA,CONSOLE             
            
# eclipse tomcat server配置            
   --解决eclipse启动无法访问localhost主页问题            
      use tomcat installation            
  publish module contexts to seperator xml            
             
set JAVA_HOME=C:/java/jdk1.7.0_79            
set JRE_HOME=C:/java/jdk1.7.0_79/jre 

#eclipse tomcat jetty debug 配置  
    加端口监听。。待续  