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
