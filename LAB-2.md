PING command 

Verifies IP-level connectivity to another TCP/IP computer by sending Internet Control Message Protocol (ICMP) echo Request messages.

a)Pinging google.com

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/a9bdaadb-5a36-44af-9199-3ea39555529c)

b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/89736805-2606-465d-8859-e24da51faf49)

> 8 packets are sent in order to obtain more reliable and accurate measurement of network performance and latency to specific destination 

c)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/4c75e424-6d09-4ce5-8721-c16aa506aeac)



Pinging localhost tests the computer's networking connection and sends a signal to our own computer which test connection between card and computer software.


***

TRACERT 

Traceroute shows us the path traffic takes to reach the website. It also displays the delays that occur at each stop.

A)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/b2e7cdf7-1c45-48ef-b4ff-cc133290bab5)



B)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/3666dcda-aec8-4dbe-b794-aa2e15c3e692)



> The system is 13 hops away from google.com

2.Wait for a while and execute the same command again. Is the output the same as the first time? Observe and compare the difference and explain the reason.
No
Different hosts are on different networks and paths are longer sometimes.Different providers have their own rules about whose traffic they are willing to carry, so the path you take may be chosen for business reasons, not necessarily because it's the shortest.The packets are sent at different time range.


***

# NETSTAT

Netstat command displays various network related information such as network connections, routing tables, interface statistics, masquerade connections, multicast memberships 


a)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/e849be2e-0b40-4444-99d1-aa250894f3ad)



b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/b6688558-1450-4084-b580-f1622fb1acd3)


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/c2690da5-3191-40b4-b9c7-14d45ed00453)


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/72dba87c-c36b-49cf-a956-38ed5944e6bf)


***

NSLOOKUP

Displays information that you can use to diagnose Domain Name System (DNS) infrastructure. Before using this tool, you should be familiar with how DNS works. The nslookup command-line tool is available only if you have installed the TCP/IP protocol.


a)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/d7b17005-d6ac-4577-9347-aaf28721daae)


b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/ac3d1cef-71fd-4f8d-9b1a-7a3231b1f928)


c)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/a9b888a3-a6c4-401e-9d4f-b591f30ba7fa)



***

ARP AND RARP

Displays and modifies entries in the Address Resolution Protocol (ARP) cache. The ARP cache contains one or more tables that are used to store IP addresses and their resolved Ethernet or Token Ring physical addresses.

a)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/889ee405-5be3-4bea-be3a-bbd02da89643)


b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/b50b98bc-92ac-4c2c-abf0-6f48281ebedf)

c.

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/10db7bda-635f-479f-8ae3-872c77508834)


d.

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/f08e0283-0cb4-4123-8a31-503b27d95566)



***

TCPDUMP

a)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/3675da5c-70e6-4be9-b85e-a03bbfdf552c)


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/a8af04c3-533e-473d-a59b-f4b09fb3e29b)


b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/6817ffe2-6c4b-4c75-97af-b58e0987dad0)



![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/808684e2-0061-4e43-b41c-32802637dbd4)



***

# WIRESHARK 

Wireshark is a software tool used to monitor the network traffic through a network interface. It is the most widely used network monitoring tool today. Wireshark is loved equally by system administrators, network engineers, network enthusiasts, network security professionals and black hat hackers. 


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/19aba1bc-0dda-434e-9e72-c300c07f616f)


a)Analyse the traffic file


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/d8cb6970-20ad-46e7-95ca-2cf77bcd5e1c)

b)Source and Destination IP of that log


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/4553898a-d0a6-4f2c-b031-594838196216)


c)Data length and checksum


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/5a0c8373-0398-4705-b818-f2609ed6bb1e)



2.

a.Find the name and type of file *Name of the file : http://192.168.31.67/1.jpg *Type of the file : image/jpeg\r\n

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/bd4413f2-9fc1-4dbd-b35a-37fe77fe973c)


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/302033df-e072-4dd7-b893-dec108c2e0fa)

b.
c.hostname

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/61883fdb-b3b8-4afd-bd95-cf43dce04a50)



![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/15ad853a-7975-4f42-861f-c1c567f45548)


3.

Sensitive information via call CONVERSATION Hi customer support team I would want to be as ... to clear this level. Could you help me with that . okay, Dont share this password with anyone. sure, L for Lazor m for masterbilt b for battlefield o for outthrust Thank you Alright thank you


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/901249bd-0c79-4b66-8fe3-4e30e3037a95)

b)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/02c94958-f334-4085-80a7-945ceb3918f0)


4.
![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/140df5cc-2c7e-4ac4-944f-fde978a08f4e)


c)

![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/a93be4ed-2e08-4116-898e-19e4bba2fee4)


d)


![image](https://github.com/archie-archana/IP-ASSIGNMENT2/assets/140914702/78aa94ec-b6ba-4162-ae87-fa217627f963)




