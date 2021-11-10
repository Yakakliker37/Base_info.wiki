- Pour connaître les réglages de swap :

`cat /proc/sys/vm/swappiness`

- Dans /etc/sysctl.conf :

`vm.swappiness = 1`

- Pour appliquer :

`sysctl -p`

- Pour contrôler la consommation de swap :

`swapon -s`

- Pour vider la swap :

`swapoff -a && swapon -a`
