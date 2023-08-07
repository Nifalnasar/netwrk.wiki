IPlab 2nd assignment 

1. PING Command:

   Ping is a fundamental networking tool that allows users to test connectivity and measure latency between devices on a network. Used for checking for the whether any devices in the network is live and reachable

**a. Use ping on google.com and document your results on the output you received. [Find the IP**
   **address, Time to live value, and round-trip time value from the results you got].**

Ans: Pinging google.com we send 4 packets and get the reply from the google server showing how many packets are send and received.

   ![1 aa](https://github.com/Nifalnasar/netwrk/assets/141356053/34f7d2af-591a-4e6e-a142-15305a3de0ce)

**b. By default, ping will send 4 packets to check the details, here you must send 8 packets to**
   **check the output over google.com. Explain the purpose of doing it.**

Ans: Sending 8 ping packets to google.com

   ![1 b](https://github.com/Nifalnasar/netwrk/assets/141356053/fefe41ae-c63b-49ff-86fb-09f90c905f89)


**C. Ping your local host. Explain the purpose of doing it.**

Ans: Pinging localhost We ping localhost generally for software testing purpose if pinging localhost fails the firewall blocking ICMP requests.

   ![1 3](https://github.com/Nifalnasar/netwrk/assets/141356053/c3da50a3-c2cc-4dca-86f4-027fd8be3ffa)

**2. Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most **
   **useful in the result. Answer the following question:**
   
Ans: Trace route commands helpful in finding exact path through which particular request is reaching from source to destination it helps in showing the 
     no of hops and it helps to resolve the hosts find the round trip time etc.

   **A. Try tracert over google.com.**
   
   Ans: Trace route google.com
     
        ![2 1](https://github.com/Nifalnasar/netwrk/assets/141356053/e9a2c12b-d832-44d0-864c-4eac09637df9)

         10 hops left to reach google.com

  **  B. Type tracert -d google.com.**
   
   Ans: when first run traceroute on google.com
        no of hops took reach google.com 10 hops.
        
        ![2 2](https://github.com/Nifalnasar/netwrk/assets/141356053/1fa01cdb-0bd6-46b3-8f86-88538c9fefb0)

     **B.2. Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain 
             the reason**

       Ans: After some time when run trace route we get same hop value.
            
           ![2 3](https://github.com/Nifalnasar/netwrk/assets/141356053/de1b4003-6bcd-42ab-bd30-ac06f1e9e6e5)

**3. You have to read about NETSTAT from the manual page or help, before answering the below questions:**


  




   

