同类产品比较：
- ActiveMQ:JMS(JAVA Message Service)规范
- RabbitMQ:AMQP(Advance Message Queue Protocol)规范
- kafka:并非某种规范实现，灵活性和性能是优势

kfka快速上手：
下载并解压kafka压缩包
运行服务

1. 运行zookeeper   ./bin/zkServer.sh
2. 运行kafka  bin/kafka-server-start.sh config/server.properties 
3. 创建topicbin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test 
4. 发消息
> bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
This is a message
This is another message

1. 创建消费者
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning 
This is a message
This is another message

1. 创建集群
cp config/server.properties config/server-1.properties
cp config/server.properties config/server-2.properties
bin/kafka-server-start.sh config/server-1.properties &
...
bin/kafka-server-start.sh config/server-2.properties &

1. 创建多个topic
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 -topic my-replicated-topic

1. 查看哪个broker在工作
bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic
Topic:my-replicated-topic   PartitionCount:1    ReplicationFactor:3 Configs:
Topic: my-replicated-topic  Partition: 0    Leader: 1   Replicas: 1,2,0 Isr: 1,2,0

1. 查看对应创建的topic
bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic test
Topic:test  PartitionCount:1    ReplicationFactor:1 Configs:
Topic: test Partition: 0    Leader: 0   Replicas: 0 Isr: 0
