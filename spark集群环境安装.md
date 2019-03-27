* ## 安装目的
  为系统执行实时分析计算数据做准备
* ## 所需组件、版本以及作用
  > *  spark-2.4.0-bin-hadoop2.7.tar.gz  进行任务密集计算，下载最新的spark安装包，但是需要下载对应得hadoop安装包，
  > 否则会出现很多异常   
  > *  hadoop-2.7.7.tar.gz 需要使用到hdfs分布式存储，下载对应的hadoop安装包 ，需要搭建hadoop集群环境，hadoop集群搭建详见：
  >    https://github.com/tg-20190318/spark/wiki/hadoop%E6%9C%BA%E5%99%A8%E5%AE%89%E8%A3%85
  > *  jak1.8 安装并配置好
  > *  scala-2.12.8.tgz 应为spark运行需要scala环境所以必须要安装并配置
* ## 前提配置
  > * 规划好服务器以及配置:<br>
    192.168.1.111  master  rom[12g] ram[95g]<br>
    192.168.1.112  slave1  rom[12g] ram[95g]<br>
    192.168.1.113  slave2  rom[12g] ram[95g]<br>
  > * 3台服务器配置好免密登陆：<br>
    创建私钥：`ssh-keygen -t rsa`<br>
    相互复制公钥：`ssh-copy-id -i ~/.ssh/id_rsa.pub root@master`<br>
  > * 3台服务器配置好hosts
  > * 3台服务器都要关闭防火墙和seliunx
  > * 环境变量配置，3台机都是一样的，安装解压目录全部一致：

  `#java config`<br>
  `export JAVA_HOME=/opt/soft/jdk1.8.0_201`<br>
  `export CLASSPATH=.:${JAVA_HOME}/jre/lib/rt.jar:${JAVA_HOME}/lib/dt.jar:${JAVA_HOME}/lib/tools.jar`<br>
  `export PATH=$PATH:${JAVA_HOME}/bin`<br>

  `#spark config`<br>
  `export SPARK_HOME=/opt/soft/spark-2.4.0-bin-hadoop2.7`<br>
  `export PATH=$PATH:${SPARK_HOME}/bin`<br>

  `#cala config`<br>
  `export SCALA_HOME=/opt/soft/scala-2.12.8`<br>
  `export PATH=$PATH:${SCALA_HOME}/bin`<br>

  `#hadoop config`<br>
  `export HADOOP_HOME=/opt/soft/hadoop-2.7.7`<br>
  `export PATH=$PATH:${HADOOP_HOME}/bin`<br>
* ## 开始安装spark环境
  * 解压安装包：tar -zxvf spark-2.4.0-bin-hadoop2.7.tar.gz
  * 创建并修改spark-env.sh配置文件：<br>
    `cp spark-env.sh.template spark-env.sh`<br>
    `vim spark-env.sh`<br>
    添加参数：<br>
   `export JAVA_HOME=/opt/soft/jdk1.8.0_201`<br>
   `export SCALA_HOME=/opt/soft/scala-2.12.8`<br>
   `export HADOOP_HOME=/opt/soft/hadoop-2.7.7`<br>
   `export HADOOP_CONF_DIR=/opt/soft/hadoop-2.7.7/etc/hadoop/`<br>
   `export SPARK_MASTER_IP=master`<br>
   `export SPARK_WORKER_MEMORY=4g`<br>
  * 新建slave文件并修改：<br>
    `cp spark-env.sh.template spark-env.sh`<br>
    `vim spark-env.sh`<br>
    添加：<br>
    `slave1`<br>
    `slave2`<br>
  * 复制3台机上的spark配置，保持一致
  * 启动spark集群环境<br>
    在主节点上：<br>
    sh /opt/soft/spark-2.4.0-bin-hadoop2.7/sbin/start-all.sh<br>
  * jps检查启动状态：<br>
    master上需要有master进程，slave上需要有worker进程
  * 其他安装文档参考：<br>
    https://blog.csdn.net/qq_21153619/article/details/81866422
   