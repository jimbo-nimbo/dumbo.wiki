first of Every thing, just look at these compatibility table, then continue

http://hbase.apache.org/book.html#hadoop

Hadoop link

https://www.digitalocean.com/community/tutorials/how-to-spin-up-a-hadoop-cluster-with-digitalocean-droplets#prerequisites

https://www.digitalocean.com/community/tutorials/how-to-install-hadoop-in-stand-alone-mode-on-ubuntu-18-04 👍  : but doesn't have config files of hadop, find config file in link before this one

if you get connection problem because of port 22 : http://blog.dongjinleekr.com/changing-port-no-of-hadoop-cluster/
and use OPT 

if you get "server: Permission denied, please try again.
server: Permission denied (publickey,password)."

make ssh key and add it to all roots and sudo users of master and nodes

install some ssh tools
sudo apt-get install openssh-server openssh-client

NEVER EVER use same hostname on your servers :!!!!!

Useful command: {

find java dir:
readlink -f /usr/bin/java | sed "s:bin/java::"

}
Hbase{

to optimize the performance read this :

http://hbase.apache.org/0.94/book/performance.html


just use the apache doc and edit these :  hbase-site, hbase-env, regionserver, backupmaster

https://www.tutorialspoint.com/hbase/hbase_installation.htm

https://medium.com/@yzhong.cs/hbase-installation-step-by-step-guide-cb73381a7a4c

its better to use java 8

export HBASE_SSH_OPTS="-p 3031"
<property>
        <name>hbase.tmp.dir</name>
        <value>/hbase/tmp</value>
        <description>Temporary directory on the local filesystem.</description>
</property>
use this

clean zookeeper data and hbase data Always you change


hbase-env.sh
export HBASE_SSH_OPTS="-p 3031"

export JAVA_HOME=/usr/lib/jvm/java-8-oracle/jre

export HBASE_MANAGES_ZK=true

hbase-site.xml
`
<property>
    <name>hbase.rootdir</name>
    <value>hdfs://nimbo1:9000/hbase</value>
  </property>


<property>
        <name>hbase.tmp.dir</name>
        <value>/home/nimbo/hadoop-data/hbase/tmp</value>
</property>


<property>
  <name>hbase.zookeeper.property.dataDir</name>
  <value>/home/nimbo/hadoop-data/hbase-zookeeper</value>
</property>


  <property>
    <name>hbase.unsafe.stream.capability.enforce</name>
    <value>false</value>
  </property>


<property>
      <name>hbase.zookeeper.property.clientPort</name>
      <value>2185</value>
 </property>

<property>
  <name>hbase.cluster.distributed</name>
  <value>true</value>
</property>

its a real ..... in master there is no  hbase.zookeeper.quorum  but it is in node 

yarn-site
<property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>


    <property>
        <name>yarn.nodemanager.aux-services.mapreduce.shuffle.class</name>
        <value>org.apache.hadoop.mapred.ShuffleHandler</value>
    </property>


    <property>
        <name>yarn.resourcemanager.hostname</name>
        <value>nimbo1</value>
    </property>

mapered-site.xml
<property>`
        <name>mapreduce.jobtracker.address</name>
        <value>nimbo1:54311</value>
    </property>

    <property>
        <name>mapreduce.framework.name</name>
        <value>yarn</value>
    </property>

core-site.xml

    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://nimbo1:9000</value>
    </property>

hadoop-env.sh


export HADOOP_SSH_OPTS="-p 3031"
export HDFS_NAMENODE_USER="nimbo"
export HDFS_DATANODE_USER="nimbo"
export HDFS_SECONDARYNAMENODE_USER="nimbo"
export YARN_RESOURCEMANAGER_USER="nimbo"
export YARN_NODEMANAGER_USER="nimbo"
hdfs-site.xml


`<property>`

`        <name>dfs.replication</name>`

`        <value>2</value>`

`    </property>`

`    <property>`

`        <name>dfs.namenode.name.dir</name>`

`        <value>file:///home/nimbo/hadoop-data/name-node</value>`

`    </property>`

`        <property>`

`        <name>dfs.datanode.data.dir</name>`

`        <value>file:///home/nimbo/hadoop-data/data-node</value>`

 `   </property>`

`}`


for special config(advance) like gc setting and xmx, xms heap memory use this link : 


https://www.ibm.com/support/knowledgecenter/en/SSCRJT_5.0.1/com.ibm.swg.im.bigsql.analyze.doc/doc/bigsql_gentune.html

also use hbase apache main doc

good and full hbase configs  :  

https://github.com/apache/hbase/blob/master/hbase-common/src/main/resources/hbase-default.xml
