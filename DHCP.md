1. Perform the following steps to capture the DHCP traffic.
a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release”. 

<img width="956" alt="a" src="https://github.com/Nifalnasar/netwrk/assets/141356053/74eb9cd2-25c6-4667-a2c8-6a86d5278e95">

b) Start up the Wireshark packet sniffer.

c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.

<img width="596" alt="B" src="https://github.com/Nifalnasar/netwrk/assets/141356053/d72122e4-edf1-4241-b2fb-11f5bba9c946">

d) Wait until the “ipconfig /renew” has terminated. Then enter the same command “ipconfig /renew” again.

<img width="757" alt="c" src="https://github.com/Nifalnasar/netwrk/assets/141356053/c58739db-5ebf-43e5-bd0a-c3e28018c986">

e) When the second “ipconfig /renew” terminates, enter the command “ipconfig/release” to release the previously-allocated IP address to your 
computer.

<img width="668" alt="d" src="https://github.com/Nifalnasar/netwrk/assets/141356053/8c8a6033-7081-46f1-87d2-4d4139f9975d">

f) Finally, enter “ipconfig /renew” to again be allocated an IP address for your 
computer.

<img width="872" alt="f" src="https://github.com/Nifalnasar/netwrk/assets/141356053/87bb41c1-bd36-4dda-9e71-680e868a9bc7">

g) Stop Wireshark packet capture

<img width="940" alt="1" src="https://github.com/Nifalnasar/netwrk/assets/141356053/dc3b1f7e-7411-4e77-b0eb-a75b5acb997b">

2. Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions. 

a) Are DHCP messages sent over UDP or TCP?
   
   DHCP messages send over UDP

<img width="943" alt="2a" src="https://github.com/Nifalnasar/netwrk/assets/141356053/ecdfbc05-a6d6-4d7d-b081-c794c43c97c7">

b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server.For each packet, indicated the source and destination port numbers.

<img width="960" alt="2b" src="https://github.com/Nifalnasar/netwrk/assets/141356053/274a2fde-96cb-44c7-a119-0375a0cb89a6">

c) What is the link-layer (e.g., Ethernet) address of your host?

<img width="907" alt="2c" src="https://github.com/Nifalnasar/netwrk/assets/141356053/25c09df7-951f-4ee5-b293-b51050d77551">

d) What values in the DHCP discover message differentiate this message from the DHCP request message?

<img width="937" alt="2ca" src="https://github.com/Nifalnasar/netwrk/assets/141356053/1e382dac-7101-40a9-9f4f-7c07e722e60e">

<img width="935" alt="2cb" src="https://github.com/Nifalnasar/netwrk/assets/141356053/60b04c0f-6ed4-4296-a883-bcfc9472c7b8">


e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the 
Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

<img width="958" alt="2ea" src="https://github.com/Nifalnasar/netwrk/assets/141356053/610d43b3-1511-4dc7-84ed-ff27f11e147b">

<img width="844" alt="2eb" src="https://github.com/Nifalnasar/netwrk/assets/141356053/2371e08e-8d80-43a6-8a11-45d8dba7a9fa">

Purpose: The transaction ID is diﬀerent so that the host can diﬀerentiate between diﬀerent requests made by the user. They help avoid duplicate conversions.

f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

<img width="746" alt="2f" src="https://github.com/Nifalnasar/netwrk/assets/141356053/2d31eac6-e0ac-4383-95b4-1bc4c0c209df">

g) What is the IP address of your DHCP server?

10.11.139.91

h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

<img width="952" alt="2h" src="https://github.com/Nifalnasar/netwrk/assets/141356053/037354fe-3b1c-4dd3-b95e-66c92fa8f70a">

<img width="946" alt="2h2" src="https://github.com/Nifalnasar/netwrk/assets/141356053/c65201ce-6250-4103-8f4f-d642350a0d6f">


i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?

There is no relay agent in our experiment, the value that relay agent indicates is 0.0.0.0

The DHCP relay agent is any TCP/IP host which is used to forward requests and replies between the DHCP server and client when the server is present on a different network.

j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.

The subnet mask line tells the client which subnet mask to use. The router line indicates where the client should send messages by default.

k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?

The client accepts the IP address given in the oﬀer message within the request message. After being oﬀered the IP address 192.168.1.101 in the oﬀer message, my client sent back a message further requesting that speciﬁc IP address.

l) Explain the purpose of the lease time. How long is the lease time in your experiment?

The purpose of lease time is to tell the client how long they can use the speciﬁc IP address assigned by the server before they will have to be assigned a new one."!The lease time in my experiment is 86400 seconds or 1 day

<img width="420" alt="2l" src="https://github.com/Nifalnasar/netwrk/assets/141356053/8081c330-a3ca-451e-9214-5ce577cda069">

m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What 
would happen if the client’s DHCP release message is lost?

The purpose of the release message is to release the IP address back to the server. "!There is no veriﬁcation that the release message has been received by the server."! If the message is lost, the client releases the IP address, but the server will not reassign that address until the clients lease on the address expires.

n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets

Yes, ARP packets are sent during the DGCP packet-exchange period.

<img width="946" alt="2n2" src="https://github.com/Nifalnasar/netwrk/assets/141356053/225d5e82-ce8c-4b4a-9f18-f802da5d6b0a">

To obtain a specific MAC address when an IP address is known, by broadcasting an ARP request message to all devices on a particular Ethernet network
To use the gathered information to create a viewable table of IP address to MAC address mappings





