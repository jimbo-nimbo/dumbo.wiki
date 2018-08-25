ufw : good firewall for linux

after install first open port the enable it.

`sudo ufw allow from/to ip`

`sudo ufw enable`


as V said "use iptables *****"

first open your trusted port then close others :)

drop just don't care that packet but reject, send a failure respond. drop hides open and close port :)

iptables 

`-A INPUT -p tcp -m tcp --dport *** -j ACCEPT`

`iptables -A INPUT -m conntrack -j ACCEPT  --ctstate RELATED,ESTABLISHED`

`iptables -A INPUT -m state --state ESTABLISHED,RELATED -j ACCEPT`

`iptables -A INPUT -j DROP`

`iptables -A OUTPUT -m state --state ESTABLISHED,RELATED -j ACCEPT`

`iptables -A OUTPUT -j DROP`

`iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT`

`iptables -A FORWARD -j DROP`

`-A OUTPUT -p tcp --sport *** -m state --state ESTABLISHED -j ACCEPT`

`iptables -A INPUT -p tcp -syn -j DROP`

`-A INPUT -j REJECT`

`-A FORWARD -j REJECT`

`-A OUTPUT -j REJECT`


allowing loopback

`-A INPUT -i lo -j ACCEPT`

`-A OUTPUT -o lo -j ACCEPT`

to log droped connections : 

`iptables -A logdrop -J LOG`


`iptables -A logdrop -J DROP`

disable portscanners : 

`iptables -A port-scan -p tcp —tcp-flags SYN,ACK,FIN,RST RST -m limit —limit 1/s -j RETURN`

`iptables -A port-scan -j DROP`

open specific ip:

`iptables -I INPUT -p tcp -s XXX.XXX.XXX.XXX -j ACCEPT`

`iptables -I OUTPUT -p tcp -d  XXX.XXX.XXX.XXX -j ACCEPT`

sources : 

https://www.techrepublic.com/blog/10-things/10-iptables-rules-to-help-secure-your-linux-box/