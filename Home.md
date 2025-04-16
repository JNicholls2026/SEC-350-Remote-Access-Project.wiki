## For viewing the current config:

```
wg

wg show

wg showconf
```

## jump box Configuration
The following commands generate and print the public and private key for the jump box:
```
wg genkey > wire_key

cat wire_key

wg pubkey < wire_key

```

The following commands will create a new interface on the jumpbox for wireguard called "wg0" and assigns it the address 172.16.0.1/29:
```
ip link add dev wg0 type wireguard

ip address add dev wg0 172.16.0.1/29

wg set wg0 private-key ./private

ip link set up dev wg0

```

This configures MGMT as a peer to jump using the Public key created when creating the client on MGMT02:
```
wg set wg0 peer **MGMT PUB Key** allowed-ips 172.16.0.2/29 endpoint 172.16.200.11:52973
```

## Firewall Configuration

This command is on LAN-to-DMZ, DMZ-to-LAN, LAN-to-MGMT, MGMT-to-LAN

```

set firewall name (all of previous line) rule 30 action accept


set firewall name (all of previous line) rule 30 destination port 52973


set firewall name (all of previous line) rule 30 protocol tcp

commit

save
```

## Wireguard Configuration

![image](https://github.com/user-attachments/assets/ac9bce0c-05a7-489b-a399-4dbd39d32acb)

Within Wireguard, to run it you go to the add tunnel feature at the bottom and select "add empty tunnel"

![image](https://github.com/user-attachments/assets/53a53cc9-fdbb-4ac0-9d96-a758f67d2ad0)

This is the configuration of the MGMT02 wireguard interface and client

![image](https://github.com/user-attachments/assets/def5de14-26e4-45b1-ad6f-3abb7955af3e)

This is the configuration for the peer tunnel connection to jump. It is the public key and End port IP of our Jump box.

![image](https://github.com/user-attachments/assets/f7df4b42-fa00-4a54-86c1-3d315fb5d053)

Here we can see the handshake between the two peers, which means that our tunnel is working and the VPN is up.

![image](https://github.com/user-attachments/assets/5aa6c7b9-ff93-4bf2-9b37-87842715a580)

Here we can see the same information that we saw in a previous screenshot. This is on the jump box which means we can see jump is using the VPN and that it is working.
