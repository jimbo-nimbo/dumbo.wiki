use its Debian and after installing edit /etc/elasticsearch/elasticsearch.yml

remember to setup ssh-keys and open firewalls between servers

our config : 


`cluster.name: ***`

`node.name: ***`

`node.master: true`

`node.data: true`

`path:`

`  data:`

`    - /home/***`

`    - /media/***`

 ` logs: /home/***`

`network.host: ***`

`http.port: ***`

`discovery.zen.ping.unicast.hosts: ["***", "***"]`


cronjobs : 

`01 * * * * hbase /usr/local/Hbase/bin/start-hbase.sh`

`01 * * * * root systemctl start elasticsearch.service`


ES_JAVA_OPTS="-Xms10g -Xmx10g" : heap memory settings

bootstrap.mlockall: true