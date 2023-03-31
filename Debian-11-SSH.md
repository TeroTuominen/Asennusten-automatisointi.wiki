

Oletuksena debian 11 ei salli SSH-liikennettä.
https://www.digitalocean.com/community/tutorials/iptables-essentials-common-firewall-rules-and-commands#service-ssh

`sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`sudo iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

`nano /etc/gdm3/daemon.conf`
`apt install openssh-server`

* cd /root
* mkdir .ssh
* cd .ssh
* nano authorized_keys #Annetaan puttyssä tehty public key
* cd /etc/ssh/
* nano sshd_config

`
* PermitRootLogin yes
* PubkeyAuthentication yes
* AuthorizedKeysFile      .ssh/authorized_keys .ssh/authorized_keys2`


* systemctl restart ssh
* sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
* sudo iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT
* sudo iptables -S
