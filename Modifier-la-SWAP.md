Pour modifier / déplacer la Swap

Exemple ou je change l'emplacement de la swap : 

`swapoff -v /dev/pve/swap`

`lvchange -an /dev/pve/swap`

`lvremove /dev/pve/swap`

`lvcreate -L 128G -n swap pve /dev/nvme0n1`

`swapon -va`


