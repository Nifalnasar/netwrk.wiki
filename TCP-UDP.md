1.Open the pcap file “tcp” in Wireshark to answer the following questions. 

A. What is the IP address and TCP port number used by the client computer (source) that is 
transferring the file to gaia.cs.umass.edu?

IP address is 192.168.1.102, TPC port number is 1161

<img width="952" alt="1 a" src="https://github.com/Nifalnasar/netwrk/assets/141356053/258732c7-8c54-405a-a8b7-57b861d56d02">

B. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and 
receiving TCP segments for this connection?

Port number is 80. IP address is 192.168.1.102

<img width="944" alt="1,b" src="https://github.com/Nifalnasar/netwrk/assets/141356053/90b5b02d-5c1d-4a51-9d63-6d0b00e041a1">

C. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?

TCP SYN segment is 0 he segment as a SYN segmen in flag is set to 1

<img width="948" alt="1,c" src="https://github.com/Nifalnasar/netwrk/assets/141356053/cdd2396a-b093-493b-8cb1-e8dce80fbafb">

D. What is the sequence number of the SYNACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the 
segment that identifies the segment as a SYNACK segment?

TCP SYN segment is 0 The acknowledgement field in the SYNACK segment is 1.

<img width="960" alt="1,d" src="https://github.com/Nifalnasar/netwrk/assets/141356053/ad86e8c2-ee9c-4287-808f-4d0c9d90a776">

E. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.

The segment No.4 contains the HTTP POST command, the sequence number of this segment is 1.

<img width="960" alt="1 e" src="https://github.com/Nifalnasar/netwrk/assets/141356053/6065103b-74da-4c46-916c-e8af19650c5f">

F. Plot the RTT graph using Wireshark.

Round Trip Time Graph

<img width="943" alt="1,f" src="https://github.com/Nifalnasar/netwrk/assets/141356053/4a3b4d83-aed4-4308-9ddb-7b818c79f5bd">

G. What is the length of each of the first six TCP segments (HTTP POST)?

<img width="955" alt="1 g" src="https://github.com/Nifalnasar/netwrk/assets/141356053/99486c37-9ce3-4ea4-8da2-c66211d38409">

H. Are there any retransmitted segments in the trace file? What did you check for (in the trace)in order to answer this question?

NO retransmitted segments, For checking the retransmission status we check the iRTT Feild since they there is no change in the iRTT feild of any packet so we can say that there no packet retransmission.

<img width="590" alt="tcp h" src="https://github.com/Nifalnasar/netwrk/assets/141356053/387eedb0-b185-4407-b641-1e60c1b32563">

I. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain  
how you calculated this value.

[Throughput= Time Duration/Total Bytes Transferred]​

<img width="944" alt="1 i" src="https://github.com/Nifalnasar/netwrk/assets/141356053/9161df4b-25b5-4a83-81f0-ed9f1f3f1286">

2. Open the pcap file “udp” in Wireshark to answer the following questions

J. Select one UDP packet from your trace. From this packet, determine how many fields the are in the UDP header. Name these fields.

1. source port; 2. destination port; 3. length; 4. checksum

<img width="959" alt="2 j" src="https://github.com/Nifalnasar/netwrk/assets/141356053/9a336adb-79fd-4166-b776-dbf48a3b0e91">

K. By consulting the displayed information in Wireshark’s packet content field for this packet, determine the length (in bytes) of each of the UDP header fields.

The UDP header has a fixed length of 8 bytes. Each of these 4 header fields is 2 bytes long

<img width="959" alt="2 k" src="https://github.com/Nifalnasar/netwrk/assets/141356053/8fc447da-28a6-4f9f-8d9f-fa88c1e1c794">

L. The value in the Length field is the length of what? Verify your claim with your captured UDP packet.

The length field specifies the number of bytes in the UDP segment (header plus data).

<img width="959" alt="2,l" src="https://github.com/Nifalnasar/netwrk/assets/141356053/7d478059-cc0c-49da-b139-d4d6f111d9d0">

M. What is the protocol number for UDP? Give your answer in both hexadecimal and decimal notation.

The ip protocol number for UDP is 11 in hex and 17 in decimal value.

<img width="960" alt="2 m" src="https://github.com/Nifalnasar/netwrk/assets/141356053/e4808570-b7bb-4d07-bf5b-a7bcc4f64a24">

N. Examine a pair of UDP packets in which your host sends the first UDP packet and the second UDP packet is a reply to this first UDP packet. (Hint: for a second packet to be sent in response to a first packet, the sender of the first packet should be the destination of the 
second packet). Describe the relationship between the port numbers in the two packets.

The source port of the UDP packet sent by the host is the same as the destination port of the reply packet, and conversely the destination port of the UDP packet sent by the host is the same as the source port of the reply packet.

<img width="956" alt="2n 1" src="https://github.com/Nifalnasar/netwrk/assets/141356053/ceb8b8c9-9083-4e05-88da-9a193e160aa5">

<img width="960" alt="2 n,2" src="https://github.com/Nifalnasar/netwrk/assets/141356053/e5c314b9-0704-487c-ba46-5064ad101217">










