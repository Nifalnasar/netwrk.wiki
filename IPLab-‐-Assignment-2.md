PING Command:

ping command sends ICMP (Internet Control Message Protocol) packets to network hosts. It is commonly used to debug or troubleshoot network issues.

a. Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].

![1a](https://github.com/Nifalnasar/netwrk/assets/141356053/ab6d00f8-6c00-4632-bc8d-69f2498f1634)

b.  For the verification of consistency.

![1b](https://github.com/Nifalnasar/netwrk/assets/141356053/50980481-0254-417e-80b0-fe979ae5020d)

c. Pinging localhost (127.0.0.1) checks basic network connectivity and confirms the TCP/IP stack's functionality on your computer.

![1c](https://github.com/Nifalnasar/netwrk/assets/141356053/d6093c2c-332d-4078-89dc-4a43cb8a9562)

2. TRACERT

Tracert provides the path, latency, and network hops data takes from your computer to a destination, aiding in network troubleshooting and identifying connectivity issues.

a.

![2a](https://github.com/Nifalnasar/netwrk/assets/141356053/2a0d3e9a-5471-45ed-809e-c4323a43f07c)

b.

![2b](https://github.com/Nifalnasar/netwrk/assets/141356053/fb910e7f-b9ce-4f4a-a6fa-bf47ce82e291)

c. My machine is 12 hops away from google.com 2.There is difference in no. of hops (14) in the new command and difference in the ipv6 adresses.

![2c](https://github.com/Nifalnasar/netwrk/assets/141356053/d96781a8-d1fc-4a86-82b3-b397a6b217ae)

3. Netstat:

a.

![3a 1](https://github.com/Nifalnasar/netwrk/assets/141356053/992b0e93-ae28-42e5-91b0-3fefdc6c581b)

![3a 2](https://github.com/Nifalnasar/netwrk/assets/141356053/2983f5aa-1bd9-4f2a-b7ba-feb8106b0f49)

b. netstat -e -s

This command will show the Ethernet statistics, including the number of bytes and packets sent and received on each network interface, as well as per-protocol statistics, such as TCP, UDP, ICMP, and others.

![3b 1](https://github.com/Nifalnasar/netwrk/assets/141356053/1028fd2c-c6dd-4f34-9465-89c603689156)

![3b 2](https://github.com/Nifalnasar/netwrk/assets/141356053/4bdb80b4-b8c6-4856-b508-8e55f53e503e)

![3b 3](https://github.com/Nifalnasar/netwrk/assets/141356053/713adaa5-ddc2-43f5-86bb-f4433a6f5c8e)

![3b 4](https://github.com/Nifalnasar/netwrk/assets/141356053/1d9c2ef3-118d-47a7-b9f4-06d8ed591a04)

4. Nslookum

a. Nslookup is used to get DNS info such as domain names, ip adress,etc.

![4a](https://github.com/Nifalnasar/netwrk/assets/141356053/e2781316-3985-4a11-b070-668af596b792)

b. A Mail Exchanger (mx) is a type of dns record which is responsible for sending and receiving email messages in a particular domain.

![4b](https://github.com/Nifalnasar/netwrk/assets/141356053/35dc3480-3968-4985-a6bc-7c53e5b07648)

c. Name server of a domain is type of DNS records which include information such as the IP addresses of the domain's web servers, mail servers, subdomains, and other DNS-related settings.

![4c](https://github.com/Nifalnasar/netwrk/assets/141356053/45aa5ef2-b1b7-42f4-9102-c93541a0f0df)


5. ARP & RARP

ARP stands for Address Resolution Protocol, the host's MAC address is fetched.

RARP stands for Reverse Address Resolution Protocol, the host's MAC address is mapped to the host's IP address.

a. Use arp command to find the gateway address and host systems hardware address.

![5a](https://github.com/Nifalnasar/netwrk/assets/141356053/90f305d9-28ee-47cc-9442-6dfdd1c11893)

b. To find arp interface for particular interface.

![5b](https://github.com/Nifalnasar/netwrk/assets/141356053/8f1499d5-1633-4e0d-8203-abf63f710dc5)

c. to delete an arp entry

-arp -d 172.20.10.1

d. to add an arp entry in arpcache.

![5c](https://github.com/Nifalnasar/netwrk/assets/141356053/c5905fa4-865d-431e-b755-9bcc80e49402)

6. TCP dump command.

![6](https://github.com/Nifalnasar/netwrk/assets/141356053/88d0fa37-43dd-4b62-8cf8-30632a2f6dcb)

a.

![6a](https://github.com/Nifalnasar/netwrk/assets/141356053/3c7b817d-7d7c-4067-90c5-1ba673113a8b)

![6b](https://github.com/Nifalnasar/netwrk/assets/141356053/51369e21-91bf-4e2a-a7c4-39eb445d9853)

7. WIRESHARK

1.

![7](https://github.com/Nifalnasar/netwrk/assets/141356053/db9903eb-3456-406a-b956-8fb411e1388d)

1.a,b,c

![7a,b,c](https://github.com/Nifalnasar/netwrk/assets/141356053/46d58ade-efc8-462d-bf22-1ab38df5a2ea)

2.a- *Name of the file : http://192.168.31.67/1.jpg *Type of the file : image/jpeg\r\n

![7 2a](https://github.com/Nifalnasar/netwrk/assets/141356053/b422d8b6-f396-4aaa-913f-3d43c8f83ee3)

2.b,c

![7 2 bc](https://github.com/Nifalnasar/netwrk/assets/141356053/f96015f5-da32-4f6b-89a6-7606bf2aba88)

3.a. Sensitive info- (CONVERSATION) Hi customer support team I would want to be as ... to clear this level. Could you help me with that . okay, Dont share this password with anyone. sure, L for Lazor m for masterbilt b for battlefield o for outthrust Thank you Alright thank you passwd:- LIMBO

![7 3a](https://github.com/Nifalnasar/netwrk/assets/141356053/3e36a15a-bd15-490a-8908-968b2149bfc0)

b.

![7 3b](https://github.com/Nifalnasar/netwrk/assets/141356053/c7365630-103b-4046-bd54-372ad195d16d)

4.

![7 4](https://github.com/Nifalnasar/netwrk/assets/141356053/de52e48b-fd44-411d-9ad8-49873a4dac67)

a.

![7 4a](https://github.com/Nifalnasar/netwrk/assets/141356053/043af39c-310c-48e0-ae70-6c87d18c8596)

b.

![7 4ab](https://github.com/Nifalnasar/netwrk/assets/141356053/9eac3eaa-176c-46bf-9f18-76999e8c6710)
![7 4b2](https://github.com/Nifalnasar/netwrk/assets/141356053/d2a6f5f2-2915-40fe-bb68-8a6090b5e7a2)

c.

![7 4c](https://github.com/Nifalnasar/netwrk/assets/141356053/81af9f33-b933-45cc-a3a2-f088cc8fcfa4)


























