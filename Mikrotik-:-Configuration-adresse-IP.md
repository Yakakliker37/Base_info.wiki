`/ ip address

/ip address add address=192.168.0.254/24 network=192.168.0.0 broadcast=192.168.0.255 interface=LAN comment="" disabled=no

/ip address add address=192.168.2.20/24 network=192.168.2.0 broadcast=192.168.2.255 interface=ISP1 comment="" disabled=no

/ip address add address=192.168.4.20/24 network=192.168.4.0 broadcast=192.168.4.255 interface=ISP2 comment="" disabled=no
`

-------------------------------

/ip address

add address=xx.xx.xx.xx/xx interface=ether1

/ip route add gateway=xx.xx.xx.yy

/ip dns

set primary-dns=zz.zz.zz.zz

set secondary-dns=ww.ww.ww.ww

