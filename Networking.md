## Getting online
You can only get online after you've mounted the CD and
initialized the network modules.
```bash
insmod /mnt/mod/net/packet/af_packet.ko
```

After that, you can simply
```bash
/mnt/ifconfig eth0 up
/mnt/udhcpc -i eth0
```
After that second command, you should so see something similar to what is shown here.
```text
udhcpc: lease of 10.0.2.15 obtained from 10.0.2.2, lease time 86400
```
Replace `10.0.2.15` and `10.0.2.2` with the IPs that showed up for you in the same spot.
```bash
/mnt/ifconfig eth0 10.0.2.15 netmask 255.255.255.0 up
/mnt/route add default gw 10.0.2.2
```

You should be online now!

You can test this with using `ping`.
```bash
ping 1.1.1.1
```
_**Note:** The ping utility defaults on looking for data to receive on Port 80._