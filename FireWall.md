ufw : good firewall for linux

after install first open port the enable it.

sudo ufw allow from/to ip

sudo ufw enable


as V said "use Iptable *****"

first open your trust port then close others :)

`iptables -A INPUT -p tcp —syn —destination-port 22 -j ACCEPT`