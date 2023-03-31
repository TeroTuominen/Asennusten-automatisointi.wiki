Oletuksena debian 11 ei salli SSH-liikennettä.
Salliaksesi liikenteen SSH:ssa:

`sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT`

`sudo iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT`

    1  nano /etc/gdm3/daemon.conf
    2  apt install openssh-server
    3  cd
    4  dir
    5  ls
    6  cd /home
    7  dir
    8  cd /root
    9  mkdir .ssh
   10  cd .ssh
   11  nano authorized_keys #Annetaan puttyssä tehty public key
   12  cd /etc/ssh/
   13  nano sshd_config
   14  systemctl restart ssh
   25  sudo iptables -A INPUT -p tcp --dport 22 -m conntrack --ctstate NEW,ESTABLISHED -j ACCEPT
   26  sudo iptables -A OUTPUT -p tcp --sport 22 -m conntrack --ctstate ESTABLISHED -j ACCEPT
   27  sudo iptables -S
