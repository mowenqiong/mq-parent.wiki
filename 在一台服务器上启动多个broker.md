步骤如下：  
1.把整个conf文件夹复制一份，叫conf2  
2.修改conf2里面的activemq.xml文件  
* 里面的brokerName不能跟原来的重复
* 数据存放的文件名称不能重复，比如：```<kahaDB directory="${activemq.data}/kahadb2"/>```
* 所有涉及的transportConnectors的端口，都要跟前面的不一样

3.修改jetty.xml,修改端口，比如```<property name="port" value="8081"/>```端口必须和前面的不一样  
4.到bin下面，复制一个activemq，叫做activemq2  
* 修改程序的pid存储文件，不能和前面的重复
```ACTIVEMQ_PIDFILE="$ACTIVEMQ_DATA/activemq2-`hostname`.pid"```
* 修改配置文件路径
```ACTIVEMQ_CONF="$ACTIVEMQ_BASE/conf2"```
* 修改端口，里面有个tcp的61616端口，要改成不一样的，最好跟activemq.xml里面的tcp的端口一致

