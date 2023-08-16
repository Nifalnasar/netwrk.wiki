1 TCP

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














