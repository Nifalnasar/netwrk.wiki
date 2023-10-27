Task 1: Network Setup We need at least three VMs:


![image](https://github.com/Nifalnasar/netwrk/assets/141356053/9b95bd0a-dabd-4e1e-81e1-626d22ef3846)
![image](https://github.com/Nifalnasar/netwrk/assets/141356053/0f11de5c-6b7c-481a-a9c3-dae5f787f7b3)

VPN client can communicate with VPN Server

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/b5b664aa-bd8e-4da6-b5b4-9fc5bfcb5315)
![image](https://github.com/Nifalnasar/netwrk/assets/141356053/d762a743-4ead-4da7-a2d2-beab5b60f8fd)

VPN Server can communicate with Host V

VPN Server and Host V must be statically configured

VPN Server

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/a2514960-d169-40c2-9226-2691dba00044)
![image](https://github.com/Nifalnasar/netwrk/assets/141356053/c9f8da12-9edb-46ee-bc5c-97e52ad800cd)


Host v

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/90e0d1ea-d47b-4aec-8de2-563c78f68034)
![image](https://github.com/Nifalnasar/netwrk/assets/141356053/8a025465-d42d-4a97-8506-90d4c4c9eb49)

Client should not be able to communicate with Host V

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/3a803813-5925-4335-a668-00e5842f500a)

Task 2: Create and Configure TUN Interface

3.1 Task 2.a: Name of the Interface

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/5ccfb3cb-5158-4c76-9618-6024c10b50b1)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/75a66fc7-ad69-4154-ba22-ff991ce89ebe)

After changing tun as the prefix of the interface as my name

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/4c134a90-b5e0-4c2c-ad7f-14be3f3057e2)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/610f2dba-846b-4848-8b98-f597ab608af2)

3.2 Task 2.b: Set up the TUN Interface

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/56fbc1d4-ded9-48cc-8e6a-bbe54845f45d)

After running the two commands,run the "ip address" command again we can notice that ip address are assigned

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/cd9e0090-e649-494f-b320-08e3b382f06a)

Task 2.c: Read from the TUN Interface

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/468c49b3-12ed-4029-8f70-71a7b47f9ab2)


• On Host U, ping a host in the 192.168.53.0/24 network. What are printed out by the tun.py program? What has happened? Why?

The tun interface 192.168.53.99 is sending ICMP packets to the host queried 192.168.53.1. This happens because when the host is pinged, the ICMP packet would be sent through the TUN interfaceas it is in the same subnet.

• On Host U, ping a host in the internal network 192.168.60.0/24, Does tun.py print out anything? Why?

Nothing is printed when ping is invoked to the 192.168.60.1. This is because the host is in an internal network, and the sent packets would not be passed to the tun interface. Since tun.py only prints when the packets are received, tun.py did not print anything in this scenario.

Task 2.d: Write to the TUN Interface

Yes, this packet is an ICMP echo request packet

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/74cf295f-8148-463f-a060-52b70c22ab7c)

3.1 Task 2.a: Name of the Interface

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/d10f9d82-e652-4028-9f93-f8de4ac33ccd)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/41a4e6b6-add1-41ff-b2e7-9b937340a09b)

After changing tun as the prefix of the interface as my name

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/263a2e9c-4f7d-4631-a20c-884f2adb067d)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/f261510e-cc60-4c2b-aa5e-0bf53619643d)

3.2 Task 2.b: Set up the TUN Interface

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/401b8ec0-260e-4a9c-836d-2028b3d0fc55)

After running the two commands,run the "ip address" command again we can notice that ip address are assigned

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/93ac4c34-9b04-4486-a180-7743fd0009e3)

Task 2.d: Write to the TUN Interface

Yes,this packet is an ICMP echo request packet

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/b5101ae7-6f55-4bb4-8f94-e71c3c2eb5de)

Task 3: Send the IP Packet to VPN Server Through a Tunnel

After modifing the code

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/263a2e9c-4f7d-4631-a20c-884f2adb067d)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/0d7c8efe-5f36-4dfe-a52a-4f19e92fd6fb)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/8bac06bf-ba51-416e-b09c-34b2741d8ca5)

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/4c4a38e1-ce9a-44e0-9e36-11c2a3e33f24)

Task 4: Set Up the VPN Server

Please modify tun_server.py, so it can do the following:

Create a TUN interface and configure it.
```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'Ananthan%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  pkt = IP(data)
  print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```
* Get the data from the socket interface; treat the received data as an IP packet.

* Write the packet to the TUN interface

```
#!/usr/bin/python3

import fcntl
import struct
import os
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000
# The IP address is set so that it is on the same subnet
# This is not the IP address that is set on the tun_client
TUN_IP = "192.168.53.98"

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
# The tun interface name should match the name set on the tun_client
ifr = struct.pack('16sH', b'uk%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the tun interface
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))
os.system("ip link set dev {} up".format(ifname))

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
# bind the socket to the specified port
sock.bind((IP_A, PORT))

while True:
  data, (ip, port) = sock.recvfrom(2048)
  print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
  # treat the received data as an IP packet
  pkt = IP(data)
  os.write(tun, bytes(pkt))

```
Before running the modified tun server.py, we need to enable the IP forwarding. Unless specifically configured, a computer will only act as a host, not as a gateway. VPN Server needs to forward packets between the private network and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a computer to behave like a gateway. IP forwarding can be enabled using the following command:


