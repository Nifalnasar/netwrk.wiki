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







