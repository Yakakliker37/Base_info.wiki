``/ ip firewall nat  `

`/ip firewall nat add action=dst-nat chain=dstnat dst-port=80 in-interface=ISP1 protocol=tcp to-addresses=192.168.1.5`
 
`/ip firewall nat add action=dst-nat chain=dstnat dst-port=80 in-interface=ISP2 protocol=tcp to-addresses=192.168.1.5 `

`/ip firewall nat add action=dst-nat chain=dstnat dst-port=25 in-interface=ISP1 protocol=tcp to-addresses=192.168.1.8`

`/ip firewall nat add action=dst-nat chain=dstnat dst-port=25 in-interface=ISP2 protocol=tcp to-addresses=192.168.1.8`
```