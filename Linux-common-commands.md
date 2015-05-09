# iptables:

```
/etc/init.d/iptables save
 
This will save all rules in /etc/sysconfig/iptables, then just enable the iptables service at start-up using:
 
/sbin/iptables-save  > /etc/iptables.rules
 
/sbin/iptables-restore < /etc/iptables.rule
 
```

# hostname:

```

/etc/sysconfig/network file.
/etc/hosts file.

```