## 消息接收确认  
JMS消息只有在被确认之后，才认为已经被成功消费了。消息的成功消费包含三个阶段：客户接收消息，客户处理消息和消息被确认。  

在事务性会话中，当一个事务被提交的时候，确认自动发生。在非事务性会话中，消息合适被确认取决于创建会话时的应答模式。改参数包含一下三个可选值：  
Session.AUTO_ACKNOWLEDGE  
Session.CLIENT_ACKNOWLEDGE
Session.DUPS_ACKNOWLEDGE