## 安装目的
需要进行kafka消息测试集成spark进行实时读取处理
## 安装之前配置
* 需要配置jdk1.8并使其生效
## 开始安装
* 下载kafka_2.10-0.10.1.1.tgz、zookeeper-3.4.13.tar.gz
* 首先安装zookeeper
  创建并修改：zoo.cfg
  cp zoo_sample.cfg zoo_sample.cfg
  修改：

`tickTime=2000`<br>
`initLimit=10`<br>
`syncLimit=5`<br>
`clientPort=2181 //每台机的端口号不能一致`<br>
`dataDir=/opt/soft/zookeeper-cluster/z1-3.4.13/data   //创建好目录`<br>
`dataLogDir=/opt/soft/zookeeper-cluster/z1-3.4.13/log  //创建好目录`<br>
`server.1=192.168.1.104:4001:5001  //同一台机需要保证端口号不一致`<br>
`server.2=192.168.1.104:4002:5002`<br>
`server.3=192.168.1.104:4003:5003`<br>
* 开始启动每个zookeeper节点
sh /opt/soft/zookeeper-cluster/z1-3.4.13/bin/zkServer.sh
* 开始安装kafka_2.10-0.10.1.1
  tar -zxvf kafka_2.10-0.10.1.1
* 修改/opt/soft/kafka-cluster_2.10-0.10.1.1/k1/config中配置文件：
server.properties：
添加配置：
broker.id=1   //每台机器都要修改不一致的id号
port=9091   //如果在同一台机则端口号不能一致
host.name=192.168.1.104  //配置正确的主机ip
listeners=PLAINTEXT://192.168.1.104:9091
log.dirs=/opt/soft/kafka-cluster_2.10-0.10.1.1/k1/data/kafka-logs    //这个一定要修改，默认会重复导致启动失败
zookeeper.connect=192.168.1.104:2181,92.168.1.104:2182,92.168.1.104:2183   //配置zookeeper集群地址
* zookeeper.properties修改：
clientPort=2181  //每台机都不能一致
