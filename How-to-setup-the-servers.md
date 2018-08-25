First start with   in the name of God
We've got 3 servers that are going the be named *changiz*, *teymoor* and *eskandar*.

## Setting up `/etc/hosts`
Put the following at the end of `/etc/hosts` file on your local machine.
```
<server1-ip> genghis
<server2-ip> hitler
<server3-ip> alexander
```

## Creating new user on servers
In this section, everything we do should be done on all 3 servers. We are going to demonstrate the steps via server 1, *changiz*, as an example.
```
$ ssh root@changiz -p 3031
# Now we're on the server
$ adduser <your-username>
# Now provide your new password and other information.
$ usermod -aG sudo <your-username>
$ cd ~<your-username>
$ mkdir .ssh
$ echo "<your-public-ssh-key>" >> .ssh/authorized_keys
```
Note that your public SSH key can be found in `~/.ssh/id_rsa.pub` on your local machine. If this file does not exist, run `ssh-keygen` first.

## Setting up SSH config file
Put the following in your own `~/.ssh/config` file:
```
Host changiz
    Hostname <server1-ip>
    User <your-username>
    Port 3031

Host teymoor
    Hostname <server2-ip>
    User <your-username>
    Port 3031

Host eskandar
    Hostname <server3-ip>
    User <your-username>
    Port 3031
```

## Everything should be fine
Now you can run `ssh changiz` and you should be logged in by your own user.