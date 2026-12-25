## What is Networking?
Networks are simply things connected.

![Network](https://github.com/user-attachments/assets/56415b26-02a4-40f6-bc75-edd098316ba6)

![Network](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Network.png?raw=true)

---
## What is the Internet?
The Internet is one giant network that consists of many, many small networks within itself.
The first iteration of the Internet was within the ARPANET project in the late 1960s. This project was funded by the United States Defence Department and was the first documented network in action. However, it wasn't until 1989 when the Internet as we know it was invented by **Tim Berners-Lee** by the creation of the World Wide Web (WWW). It wasn't until this point that the Internet started to be used as a repository for storing and sharing information.

![Internet](https://assets.tryhackme.com/additional/networking-fundamentals/intro-to-networking/what-is-the-internet/internet2.png)

Type of Network:
- private network
- public network

![Internet](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Internet.png?raw=true)

---
## Identifying Devices on a Network
# IP Addresses (Internet Protocol)
IP Address can be used as a way of identifying a host on a network for a period of time.

![IP address](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/MAC.png?raw=true)

IP address is a set of numbers that are divided into four octets. The value of each octet will summarise to be the IP address of the device on the network.

Public IP addresses are given by your Internet Service Provider (or ISP).

IPv6 is a new iteration of the Internet Protocol addressing scheme to help tackle this issue.
- Supports up to 2^128 of IP addresses (340 trillion-plus), resolving the issues faced with IPv4.
- More efficient due to new methodologies.

![IP address](https://assets.tryhackme.com/additional/networking-fundamentals/intro-to-networking/ipv6.png)

# MAC Addresses (Media Access Control).
MAC address is a twelve-character hexadecimal number (a base sixteen numbering system used in computing to represent numbers) split into two's and separated by a colon.

The first six characters represent the company that made the network interface, and the last six is a unique number.

![MAC address](https://cdn-images.tryhackme.com/user-uploads/5de96d9ca744773ea7ef8c00/room-content/394caee97fb1b9f7b5a5f7a7ea0a9f71.png)

Interesting thing with MAC addresses is that they can be faked or "spoofed" in a process known as spoofing. This spoofing occurs when a networked device pretends to identify as another using its MAC address.
A firewall is configured to allow any communication going to and from the MAC address of the administrator. If a device were to pretend or "spoof" this MAC address, the firewall would now think that it is receiving communication from the administrator when it isn't.

![spoofing](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/spoofing%20.png?raw=true)

![spoofing](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/mac%20spoofing.png?raw=true)

![flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/flag.png?raw=true)

![flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/IP%20and%20MAC.png?raw=true)

## Ping (ICMP)
Ping is one of the most fundamental network tools available to us. Ping uses ICMP (Internet Control Message Protocol) packets to determine the performance of a connection between devices, for example, if the connection exists or is reliable.

`ping IP address or website URL`

![ping](https://github.com/user-attachments/assets/7c53db7f-d736-4ea8-aa7b-237d80ffce99)

![ping flag](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/ping%20flag.png?raw=true)

![ping task](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Ping%20task.png?raw=true)

![ping task](https://github.com/abdullahmohamed000/CAT_Tasks/blob/main/Images/Task2.png?raw=true)

