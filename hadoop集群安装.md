* ## 安装目的
   * 根据spark版本进行下载安装，主要是为spark集群提供hdfs文件分布式存储提供服务
* ## 安装具体步骤以及配置
   * 已经做了安装前的配置
   * 解压hadoop安装包<br>
     tar  -xvf   hadoop-2.7.7.tar.gz<br>
   * 创建目录：<br>
    `mkdir  /root/hadoop`<br>
    `mkdir  /root/hadoop/tmp`<br>
    `mkdir  /root/hadoop/var`<br>
    `mkdir  /root/hadoop/dfs`<br>
    `mkdir  /root/hadoop/dfs/name`<br>
    `mkdir  /root/hadoop/dfs/data`<br>
   * 修改/opt/hadoop/hadoop-2.8.0/etc/hadoop目录内的一系列文件
     1. core-site.xml
     在<configuration>节点内加入配置:

 `<property>`

        `<name>hadoop.tmp.dir</name>`

        `<value>/root/hadoop/tmp</value>`

        `<description>Abase for other temporary directories.</description>`

   `</property>`

   `<property>`

        `<name>fs.default.name</name>`

        `<value>hdfs://hserver1:9000</value>`

   `</property>`

`</configuration>`
   * 修改hadoop-env.sh
  `将export   JAVA_HOME=${JAVA_HOME}`

         修改为：

         `export   JAVA_HOME=/opt/java/jdk1.8.0_121`
   * 修改hdfs-site.xml
在<configuration>节点内加入配置:

`<property>`

   `<name>dfs.name.dir</name>`

   `<value>/root/hadoop/dfs/name</value>`

   `<description>Path on the local filesystem where theNameNode stores the namespace and transactions logs persistently.</description>`

`</property>`

`<property>`

   `<name>dfs.data.dir</name>`

   `<value>/root/hadoop/dfs/data</value>`

   `<description>Comma separated list of paths on the localfilesystem of a DataNode where it should store its blocks.</description>`

`</property>`

`<property>`

   `<name>dfs.replication</name>`

   `<value>2</value>`

`</property>`

`<property>`

      `<name>dfs.permissions</name>`

      `<value>false</value>`

      `<description>need not permissions</description>`

`</property>`
   * 复制文件mapred-site.xml.template的文件，然后改名为mapred-site.xml
   修改这个新建的mapred-site.xml文件，在<configuration>节点内加入配置:

 `<property>`

   `<name>mapred.job.tracker</name>`

   `<value>hserver1:49001</value>`

`</property>`

`<property>`

      `<name>mapred.local.dir</name>`

       `<value>/root/hadoop/var</value>`

`</property>`


`<property>`

       `<name>mapreduce.framework.name</name>`

       `<value>yarn</value>`

`</property>`
   * 修改slaves文件
hserver2
hserver3

   * yarn-site.xml文件
在<configuration>节点内加入配置(注意了，内存根据机器配置越大越好，我这里只配2个G是因为机器不行):

`<property>`

        `<name>yarn.resourcemanager.hostname</name>`

        `<value>hserver1</value>`

   `</property>`

   `<property>`

        `<description>The address of the applications manager interface in the RM.</description>`

        `<name>yarn.resourcemanager.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8032</value>`

   `</property>`

   `<property>`

        `<description>The address of the scheduler interface.</description>`

        `<name>yarn.resourcemanager.scheduler.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8030</value>`

   `</property>`

   `<property>`

        `<description>The http address of the RM web application.</description>`

        `<name>yarn.resourcemanager.webapp.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8088</value>`

   `</property>`

   `<property>`

        `<description>The https adddress of the RM web application.</description>`

        `<name>yarn.resourcemanager.webapp.https.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8090</value>`

   `</property>`

   `<property>`

        `<name>yarn.resourcemanager.resource-tracker.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8031</value>`

   `</property>`

   `<property>`

        `<description>The address of the RM admin interface.</description>`

        `<name>yarn.resourcemanager.admin.address</name>`

        `<value>${yarn.resourcemanager.hostname}:8033</value>`

   `</property>`

   `<property>`

        `<name>yarn.nodemanager.aux-services</name>`

        `<value>mapreduce_shuffle</value>`

   `</property>`

   `<property>`

        `<name>yarn.scheduler.maximum-allocation-mb</name>`

        `<value>2048</value>`

        `<discription>每个节点可用内存,单位MB,默认8182MB</discription>`

   `</property>`

   `<property>`

        `<name>yarn.nodemanager.vmem-pmem-ratio</name>`

        `<value>2.1</value>`

   `</property>`

   `<property>`

        `<name>yarn.nodemanager.resource.memory-mb</name>`

        `<value>2048</value>`

`</property>`

   `<property>`

        `<name>yarn.nodemanager.vmem-check-enabled</name>`

        `<value>false</value>`

</property>

   * 启动hadoop
   * 在namenode上执行初始化
     `sh /opt/soft/hadoop-2.7.7/etc/hadoop  namenode  -format`
   * 执行启动脚本： ./start-all.sh
   * 测试hadoop
     `http://192.168.119.128:50070/`
     应该有的端口：50070、8080
   * 其他安装参考：<br>
     
     https://blog.csdn.net/pucao_cug/article/details/71698903

