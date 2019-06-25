* Download hadoop-3.2.0.zip from apache hadoop site and extract into a new folder (recommended folder name: hadoop)
* Replace `C:\hadoop\hadoop-3.2.0\bin` folder with binaries from [https://github.com/s911415/apache-hadoop-3.1.0-winutils](https://github.com/s911415/apache-hadoop-3.1.0-winutils)
* Modify the `c:\hadoop\hadoop-3.2.0\etc\hadoop\core-site.xml` as below 
```  
<configuration>
	<property>
		<name>fs.defaultFS</name>
		<value>hdfs://localhost:9200</value>
	</property>
</configuration>
```   
* Modify the `c:\hadoop\hadoop-3.2.0\etc\hadoop\mapred-site.xml` as below
```   
<configuration>
	<property>
     <name>mapreduce.job.user.name</name>
     <value>%USERNAME%</value>
   </property>

   <property>
     <name>mapreduce.framework.name</name>
     <value>yarn</value>
   </property>

  <property>
    <name>yarn.apps.stagingDir</name>
    <value>/user/%USERNAME%/staging</value>
  </property>

  <property>
    <name>mapreduce.jobtracker.address</name>
    <value>local</value>
  </property>

</configuration>
```   
* Modify the `c:\hadoop\hadoop-3.2.0\etc\hadoop\hdfs-site.xml` as below
```
<configuration>
	<property>
       <name>dfs.replication</name>
       <value>1</value>
   </property>
   <property>
       <name>dfs.namenode.name.dir</name>
       <value>file:///C:/Users/135670/Vijay/hadoop/hadoop-3.2.0/data/namenode</value>
   </property>
   <property>
       <name>dfs.datanode.data.dir</name>
       <value>file:///C:/Users/135670/Vijay/hadoop/hadoop-3.2.0/data/datanode</value>
   </property>
</configuration>
```
* Modify the `c:\hadoop\hadoop-3.2.0\etc\hadoop\yarn-site.xml` as [yarn-site.xml]().
* Append below config path to the `c:\hadoop\hadoop-3.2.0\etc\hadoop\hadoop-env.cmd`, as [hadoop-env.cmd]().
```
set HADOOP_PREFIX=%HADOOP_HOME%
set HADOOP_CONF_DIR=%HADOOP_PREFIX%\etc\hadoop
set YARN_CONF_DIR=%HADOOP_CONF_DIR%
set PATH=%PATH%;%HADOOP_PREFIX%\bin
```
* Start HDFS using command `C:\hadoop\hadoop-3.2.0\sbin>start-dfs.cmd`
    * To format the file system, use command `C:\hadoop\hadoop-3.2.0\bin>hdfs.cmd namenode -format`

* Copied the jar file `hadoop-yarn-server-timelineservice-3.2.0.jar` from `C:\hadoop\hadoop-3.2.0\share\hadoop\yarn\timelineservice\hadoop-yarn-server-timelineservice-3.2.0.jar` to the path `C:\hadoop\hadoop-3.2.0\share\hadoop\yarn\`

* Start YARN using command `C:\hadoop\hadoop-3.2.0\sbin>start-yarn.cmd`

