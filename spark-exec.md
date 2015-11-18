执行语句：
/opt/cloudera/parcels/CDH/bin/spark-submit --master spark://10.1.0.141:7077 --class com.lewatek.HelloWord --executor-memory 3g /home/xinzhang/sparksqlfirst.jar /fuse_data/user/hive/warehouse/bilog.db/AppEventRequest/201401/AppEventRequest_20140101.log.gz 
hdfs://master.dw.lewatek.com:8020/user/hive/warehouse/bilog.db/AppEventRequest/201401/AppEventRequest_20140101.log.gz 
hdfs://master.dw.lewatek.com:8020/net_bi/people.txt 
bin/spark-shell --master spark://10.1.0.141:7077  -executor-memory 3g   
a