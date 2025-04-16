## For viewing the current config:

```
wg

wg show

wg showconf
```

## jump box Configuration

```
ip link add dev wg0 type wireguard

ip address add dev wg0 172.16.0.1/29

ip link set up dev wg0
```

```
wg set wg0 peer **MGMT PUB Key** allowed-ips 172.16.0.2/29 endpoint 172.16.200.11:52973
```

