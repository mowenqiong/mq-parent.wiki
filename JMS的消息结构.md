JMS由消息头，消息属性和消息体组成  

***
**消息头**  
包含消息的识别信息和路由信息，消息头包含一些标准的属性如下：  
1. JMSDestination  
消息发送的目的地，主要是指queue和topic，自动分配    
2. JMSDeliveryMode  
传送模式，有两种：持久模式和非持久模式。一条持久性的消息应该被传送“一次仅仅一次”，这意味着如果JMS提供者出现故障，该消息并不会丢失，它会在服务器恢复之后再次传递。一条非持久的消息最多会传递一次，这意味着服务器如果出现故障，该消息将永远丢失。自动分配  
3. JMSExpiration  
消息过期时间，等于timeToLive值加上发送时刻的CMT时间值。如果destination的send方法中的timeToLive值等于零，则JMSExpiration被设置为零，表示该消息永不过期。如果发送后，在消息过期时间之后消息还没有被发送到目的地，则该消息被清除。自动分配  
4. JMSPriority  
消息优先级，从0-9十个级别，0-4是普通消息，5-9是加急消息。JMS不要求JMS Provider严格按照这十个优先级发送消息，但必须保证加急消息要优先于普通消息到达。默认是4级。自动分配  
5. JMSMessageID  
唯一标识每个消息的标识，由JMS Provider产生。自动分配  
6. JMSTimestamp  
一个JMS Provider在调用send方法时自动设置的，它是消息被发送和消费者实际接收的时间差。自动分配  
7. JMSCorrelationID  
用来连接到另外一个消息，典型的应用是在回复消息中连接到原消息。在大多数情况下，JMSCorrelationID用于将一条消息标记为对JMSMessageID标识的上一条消息的应答，不过JMSMessageID可以是任何值，不仅仅是JMSMessageID。由开发者设置  
8. JMSReplyTo  
提供本消息回复消息的目的地。由开发者设置  
9. JMSType  
消息类型的标识符。由开发者设置  
10. JMSRedelivered    
如果一个客户端收到一个设置了JMSRedelivered属性的消息，则表示可能客户端曾经在早些时候收到过该消息，但没有签收（acknowledged）。如果
该消息被重新传送，JMSRedelivered=true,反之，JMSRedelivered=false。自动设置  

**消息体**  
JMS API定义了5种消息体格式，也叫消息类型，可以使用不同形式发送数据，并可以兼容现有的消息格式。包括TextMessage,MapMessage,BytesMessage,StreamMessage,ObjectMessage。

**消息属性**  
包含以下三种类型的属性：  
1. 应用程序设置和添加的属性，比如：  
`Message.setStringProperty("username",username)`  
2. JMS定义的属性  
使用“JMSX”作为属性名的前缀，connection.getMetaData().getJMSXPropertyNames(),方法返回所有连接支持的JMSX属性的名字。  
JMSXUserID:发送消息的用户标识，发送时提供商设置  
JMSAppID：发送消息的应用标识，发送时提供商设置

3. JMS供应商特定的属性  


