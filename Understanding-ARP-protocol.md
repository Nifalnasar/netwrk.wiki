1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET
message. 

a. What is the 48-bit Ethernet address of your computer?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/aca826ae-f4bc-4c0f-925c-e52455b5a055)

b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/2242da98-f752-42e3-ae71-80cb61a6adcb)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/c0fcb4e3-f161-4fab-990f-eb153a040166)

2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.
a. What is the value of the Ethernet source address?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/d9d19dec-2702-4a7c-9f9f-e785d0401d25)

b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/b43c1221-54a8-43c4-938b-a75d2ad7872d)

c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/eb842614-0ce2-4f9a-903e-da306109ff0c)

3. Answer the following questions based on the contents of the ARP Request packets.

a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/644039da-3001-4c15-baac-47df6704fe46)

b. Give the hexadecimal value for the two-byte Ethernet Frame type field. 

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/b0e2b4cf-5708-4a09-9b35-6764c420cf10)

c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/a9121ab6-69f9-4fb9-bce5-0677847b306d)

d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?

Value: 0x0001

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/8c3d207a-681b-4887-9f57-493e62eabf1d)

e. Does the ARP message contain the IP address of the sender?

Yes, ARP contains sender IP address.

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/30e46125-ce16-4e57-b4e6-53bbf5fc810f)

f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/04256e8f-46ab-426b-874d-9d65a7f39c40)

4. Answer the following questions based on the contents of the ARP Reply packets.

a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/fe99ace9-6ccf-4884-98d6-fb7ffc8d2f71)

b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?

Value:2

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/810399e6-146d-4eef-bc24-b3963d237588)

c. Where in the ARP message does the “answer” to the earlier ARP request appear –the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/6bd70251-03c3-423a-94f8-50690b835dcf)

d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?

![image](https://github.com/Nifalnasar/netwrk/assets/141356053/8f7b2660-1546-4849-94cb-f77c5a17777b)

e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?

There is no reply in this trace, because we are not at the machine that sent the request. The ARP request isbroadcast, but arp reply is an unicast packet, only the targeted machine will receive it or the specified devicewith that ip may be down in the network or we can say that device specified may have changed the ip address.








