同类产品比较：
- ActiveMQ:JMS(JAVA Message Service)规范
- RabbitMQ:AMQP(Advance Message Queue Protocol)规范
- kafka:并非某种规范实现，灵活性和性能是优势

kafka快速上手：
下载并解压kafka压缩包
运行服务

1. 运行zookeeper   ./bin/zkServer.sh

2. 运行kafka  bin/kafka-server-start.sh config/server.properties 

3. 创建topicbin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test 

4. 发消息
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test

5. 创建消费者
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning 

6. 创建集群
cp config/server.properties config/server-1.properties
cp config/server.properties config/server-2.properties
bin/kafka-server-start.sh config/server-1.properties &
...
bin/kafka-server-start.sh config/server-2.properties &

7. 创建多个topic
bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 -topic my-replicated-topic

8. 查看哪个broker在工作
bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic

9. 查看对应创建的topic
bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic test

