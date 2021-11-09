`/interface ethernet`

`set [ find default-name=ether1 ] advertise=100M-full,1000M-half,1000M-full mtu=1492 rx-flow-control=on tx-flow-control=on`

`/interface vlan`

`add interface=ether1 name=vlan4001 vlan-id=4001`

`/interface pppoe-client`

`add add-default-route=yes allow=pap,chap dial-on-demand=yes disabled=no interface=vlan4001 name=FibreAlpha password=password use-peer-dns=yes user=login@adsl3.alphl.btthd.telco`

`/interface list`

`add name=WAN`

`add name=LAN`

`/interface wireless security-profiles`

`set [ find default=yes ] supplicant-identity=MikroTik`

`/ip pool`

`add name=dhcp ranges=192.168.0.110-192.168.0.253`

`/ip dhcp-server`

`add address-pool=dhcp disabled=no interface=ether2 lease-time=23h59m59s name=DHCP`

`/interface bridge port`

`add interface=ether4`

`/interface detect-internet`

`set detect-interface-list=WAN internet-interface-list=WAN`

`/interface list member`

`add interface=FibreAlpha list=WAN`

`add interface=ether2 list=LAN`

`/ip address`

`add address=192.168.0.254/24 interface=ether2 network=192.168.0.0`

`/ip dhcp-server network`

`add address=192.168.0.0/24 dns-server=192.168.0.254,8.8.8.8,8.8.4.4 gateway=192.168.0.254 netmask=24`

`/ip dns`

`set allow-remote-requests=yes`

`/ip firewall nat`

`add action=masquerade chain=srcnat src-address=192.168.0.0/24`

`/ip firewall service-port`

`set sip disabled=yes`

`/ip smb`

`set domain=Router`

`/system clock`

`set time-zone-name=Europe/Paris`

`/system package update`

`set channel=long-term`

`/tool graphing interface`

`add interface=FibreAlpha`

`add interface=ether1`

`add interface=ether2`

`/tool traffic-monitor`

`add disabled=yes interface=FibreAlpha name=PPOE`

`add disabled=yes interface=ether1 name=ETH1`