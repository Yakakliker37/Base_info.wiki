**Message d'erreur :**

*Proxdom06 iscsid[1771]: connect to 172.31.255.251:3260 failed (Connection refused)*

**Solution :**


- On liste les sessions en cours

`iscsiadm -m session -o show`


```
root@proxdom04:~# iscsiadm -m session -o show
tcp: [1] 172.31.255.251:3260,1 iqn.2000-01.com.synology:TOU-NAS-DOM-01.Target-1.2860ce7109 (non-flash)
root@proxdom04:~#
``` 


- On déconnecte la session en cours

```
iscsiadm -m node -T iqn.2000-01.com.synology:TOU-NAS-DOM-01.Target-1.2860ce7109 -p 172.31.255.251:3260 -u
```


- On supprime la connexion iscsi

```
iscsiadm -m node -o delete -T iqn.2000-01.com.synology:TOU-NAS-DOM-01.Target-1.2860ce7109
```


**Liens :**

https://forum.proxmox.com/threads/iscsi-connection-failed.66833/

