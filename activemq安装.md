## 环境  
* activemq版本5.9.0
* 安装系统CentOS Linux release 7.2

## 安装步骤
### 1.下载压缩包，解压缩到/usr/local/activemq下面  
下载  
`wget http://archive.apache.org/dist/activemq/apache-activemq/5.9.0/apache-activemq-5.9.0-bin.tar.gz`    
压缩包解压到/usr/local/activemq  
`tar zxvf apache-activemq-5.9.0-bin.tar.gz -C /usr/local/activemq`  
建立软链接  
`ln -s apache-activemq-5.9.0 activemq`  

### 2.启动
切换到/usr/local/activemq/activemq/bin目录,执行`./activemq start`启动，或者`./activemq start > /tmp/activemqlog`启动并指定日志位置  
使用`ps ef|grep activemq`查看activemq是否启动

### 3.关闭
切换到/usr/local/activemq/activemq/bin目录,执行`./activemq stop`关闭

### 4.端口
JMS服务默认端口是61616，管理控制台的端口是8161,访问地址[host]:8161/admin,账号密码默认都是admin

