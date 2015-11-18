安装hadoop
1.
 hadoop-env.sh
export JAVA_HOME=/opt/jdk1.7.0_75
export HADOOP_COMMON_LIB_NATIVE_DIR=/opt/hadoop-2.4.1/lib/native
export HADOOP_OPTS="-Djava.library.path=/opt/hadoop-2.4.1/lib"
2.core-site.xml，做如下配置：
<!-- 指定hdfs的nameservice为ns1 -->
<property><name>fs.defaultFS</name><value>hdfs://ns1</value></property>
<!-- 指定zookeeper地址 -->
<property><name>ha.zookeeper.quorum</name><value>s1:2181,s2:2181,s3:2181</value></property>
<property>
  <name>io.compression.codecs</name>
  <value>org.apache.hadoop.io.compress.GzipCodec,
         org.apache.hadoop.io.compress.DefaultCodec,
         com.hadoop.compression.lzo.LzoCodec,
         com.hadoop.compression.lzo.LzopCodec,
         org.apache.hadoop.io.compress.BZip2Codec</value>
</property>
<property><name>io.compression.codec.lzo.class</name><value>com.hadoop.compression.lzo.LzoCodec</value></property>
<property><name>hadoop.tmp.dir</name><value>/opt/hadoop-2.4.1/tmp</value></property>
<property><name>hadoop.proxyuser.hadoop.hosts</name><value>*</value></property>
<property><name>hadoop.proxyuser.hadoop.groups</name><value>*</value></property>
<property><name>hadoop.native.lib</name><value>true</value></property>
<property><name>ha.zookeeper.session-timeout.ms</name><value>60000</value></property>
<property><name>ha.failover-controller.cli-check.rpc-timeout.ms</name><value>60000</value></property>
<property><name>ipc.client.connect.timeout</name><value>20000</value></property>


3.hdfs-site.xml
alias vi=vim

<configuration>
<!--指定hdfs的nameservice为ns1，需要和core-site.xml中的保持一致 -->
<property><name>dfs.nameservices</name><value>ns1</value></property>
<!-- ns1下面有两个NameNode，分别是nn1，nn2 --> 
<property><name>dfs.ha.namenodes.ns1</name><value>nn1,nn2</value></property>
<!-- nn1的RPC通信地址 --> 
<property><name>dfs.namenode.rpc-address.ns1.nn1</name><value>s1:9000</value></property>
<!-- nn1的http通信地址 --> 
<property><name>dfs.namenode.http-address.ns1.nn1</name><value>s1:50070</value></property>
<!-- nn2的RPC通信地址 --> 
<property><name>dfs.namenode.rpc-address.ns1.nn2</name><value>s2:9000</value></property>
<!-- nn2的http通信地址 --> 
<property><name>dfs.namenode.http-address.ns1.nn2</name><value>s2:50070</value></property>
<!-- 指定NameNode的元数据在JournalNode上的存放位置 --> 
<property><name>dfs.namenode.shared.edits.dir</name><value>qjournal://s1:8485;s2:8485;s3:8485/ns1</value></property>
<!-- 指定JournalNode在本地磁盘存放数据的位置 --> 
<property><name>dfs.journalnode.edits.dir</name><value>/opt/hadoop-2.4.1/journal</value></property>
<!-- 开启NameNode失败自动切换 --> 
<property><name>dfs.ha.automatic-failover.enabled</name><value>true</value></property>
<!-- 配置失败自动切换实现方式 --> 
<property><name>dfs.client.failover.proxy.provider.ns1</name><value>org.apache.hadoop.hdfs.server.namenode.ha.ConfiguredFailoverProxyProvider</value></property>
<!-- 配置隔离机制方法，多个机制用换行分割，即每个机制暂用一行--> 
<property><name>dfs.ha.fencing.methods</name>
<value>
sshfence
shell(/bin/true)
</value></property>
<!-- 使用sshfence隔离机制时需要ssh免登陆 --> 
<property><name>dfs.ha.fencing.ssh.private-key-files</name><value>/root/.ssh/id_rsa</value></property>
<!-- 配置sshfence隔离机制超时时间 --> 
<property><name>dfs.ha.fencing.ssh.connect-timeout</name><value>30000</value></property>
<property><name>dfs.replication</name><value>2</value></property> 
</configuration>



4.cp mapred-site.xml.template mapred-site.xml
mapred-site.xml
<configuration>
<!-- 指定mr框架为yarn方式 -->
<property><name>mapreduce.framework.name</name><value>yarn</value></property>
<property><name>mapred.map.output.compress</name><value>true</value></property>
<property><name>mapred.map.output.compress.codec</name><value>com.hadoop.compression.lzo.LzoCodec</value></property>
</configuration>


5.yarn-site.xml
<configuration>
<!-- Site specific YARN configuration properties --> 
<!-- 指定resourcemanager地址 -->
<property><name>yarn.resourcemanager.hostname</name><value>s1</value></property>
<!-- 指定nodemanager启动时加载server的方式为shuffle server -->
<property><name>yarn.nodemanager.aux-services</name><value>mapreduce_shuffle</value></property>
<property><name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name><value>org.apache.hadoop.mapred.ShuffleHandler</value></property> 
<property><name>yarn.resourcemanager.address</name><value>s1:8032</value></property> 
<property><name>yarn.log-aggregation-enable</name><value>true</value></property> 
<!-- YARN 的 HA 配置 --> 
<property><name>yarn.resourcemanager.ha.enabled</name><value>true</value></property> 
<property><name>yarn.resourcemanager.cluster-id</name><value>yarnHA</value></property>
<property><name>yarn.resourcemanager.ha.rm-ids</name><value>rm1,rm2</value></property>
<property><name>yarn.resourcemanager.hostname.rm1</name><value>s1</value></property>
<property><name>yarn.resourcemanager.hostname.rm2</name><value>s2</value></property>
<property><name>yarn.resourcemanager.zk-address</name><value>s1:2181,s2:2181,s3:2181</value></property>
</configuration> 

6.slaves
修改slaves(slaves是指定子节点的位置，因为要在zhangxin01上启动HDFS、在zhangxin03启动yarn，所以zhangxin01上的slaves文件指定的是datanode的位置，zhangxin03上的slaves文件指定的是nodemanager的位置)
s1
s2
s3

2.5启动zookeeper集群
./zkServer.sh status

2.6启动journalnode（在zhangxin01上启动所有journalnode，注意：是调用的hadoop-daemons.sh这个脚本，注意是复数s的那个脚本）
sbin/hadoop-daemons.sh start journalnode(daemons走的是ssh协议，可以同时启用多个进程)
#运行jps命令检验，s2,s3上多了JournalNode进程
2.7格式化HDFS
#在s11上执行命令:
hadoop namenode -format
#格式化后会在根据core-site.xml中的hadoop.tmp.dir配置生成个文件，这里我配置的是/zhangxin/hadoop-2.2.0/tmp，
#然后将/zhangxin/hadoop-2.2.0/tmp拷贝到zhangxin02的/zhangxin/hadoop-2.2.0/下。
scp -r tmp/ zhangxin:/zhangxin/hadoop-2.2.0/
2.8格式化ZK(在zhangxin01上执行即可)
hdfs zkfc -formatZK
zkCli.sh 
2.9启动HDFS(在zhangxin01上执行)
sbin/start-dfs.sh
2.10启动YARN(#####注意#####：是在zhangxin03上执行start-yarn.sh，把namenode和resourcemanager分开是因为性能问题，因为他们都要占用大量资源，所以把他们分开了，他们分开了就要分别在不同的机器上启动)
sbin/start-yarn.sh

到此，hadoop2.4.1配置完毕，可以统计浏览器访问:
http://10.0.8.2:50070

http://192.168.1.202:50070
验证HDFS HA
首先向hdfs上传一个文件
hadoop fs -put /etc/profile /profile
hadoop fs -ls /
然后再kill掉active的NameNode
kill -9 <pid of NN>

sbin/hadoop-daemon.sh start namenode 
验证YARN：
运行一下hadoop提供的demo中的WordCount程序：
hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.2.0.jar wordcount /profile /out

netstat -ntpl |grep 50070