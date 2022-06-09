_**使用OptilogServer**_

OptilogServer~~简称OS~~，是一个通过Socket使用UDP协议的远程日志接收系统，可以接受由OptilogClient发出的日志。
\
首先，你要下载的OptilogServer（最新版本的OptilogServer要搭配最新版的OptilogClient，否则可能有兼容问题）
\
地址：[OptilogServer-Latest-Releases](https://github.com/OptiJava/Optilog-Server/releases/latest)
\
OptilogServer的配置文件与客户端有所不同：
\
#OptilogServer最多只有这些配置项，所有级别的日志只能输出到同一目录，不能改文件名，只支持json格式配置文件且不能在classpath中，功能比OptilogClient要少很多。
\
#在'附加功能'那一章中提到的功能OptilogServer都没有，他只是一个没有感情的收日志机器人。。。但OptilogServer也可以像客户端那样log.xxx("")
\
#开始接收由客户端发出的日志的命令是：log.command("%StartServer");这条语句实际上就是开始监听你在配置文件上写的socketNumber端口号的那个端口
\
`{`
\
  `"printInfo": true,`
\
  `"printError": true,`
\
  `"printPath": "D:\\Program\\logs",` <-这是文件输出路径

 `"printWarn": true,`
\
  `"printDebug": true,`
\
  `"printFatal": true,`
\
  `"consoleInfo": true,`
\
  `"consoleDebug": true,`
\
  `"consoleError": true,`
\
  `"consoleWarn": true,`
\
  `"consoleFatal": true,`
\
  `"socketNumber": 65535`
\
`}`