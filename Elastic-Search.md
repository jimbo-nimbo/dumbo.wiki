use its Debian and after installing edit /etc/elasticsearch/elasticsearch.yml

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
