## Getting online
You can only get online after you've mounted the CD and
initialized the network modules.
```bash
/mnt/bin/insmod /mnt/mod/net/packet/af_packet.ko
```

After that, you can simply
```bash
ifconfig eth0 up
udhcpc -i eth0
```
After that second command, you should so see something similar to what is shown here.
```text
udhcpc: lease of [x.x.x.x] obtained from [y.y.y.y], lease time [...]
```
These will be needed for the next section.
```bash
route add default gw [y.y.y.y]
```
_**Note:** This section is currently borked due to a missing module. It will be added sometime in the future to be functional._

You should be online now!