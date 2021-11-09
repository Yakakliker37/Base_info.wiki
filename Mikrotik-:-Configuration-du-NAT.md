` / ip firewall nat 

/ip firewall nat add action=masquerade chain=srcnat out-interface=ISP1

/ip firewall nat add action=masquerade chain=srcnat out-interface=ISP2
`