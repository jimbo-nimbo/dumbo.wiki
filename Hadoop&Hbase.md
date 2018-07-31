Hadoop link
file : http://www-eu.apache.org/dist/hadoop/common/hadoop-3.0.3/hadoop-3.0.3.tar.gz 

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
}
