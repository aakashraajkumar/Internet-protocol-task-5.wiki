### **Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.**

![dhcp1](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/414a8e1a-8797-4435-84af-e9d01a6a154c)

**Now go back to the Windows Command Prompt and enter “ipconfig /renew”.**

![dhcp2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/92d7fcef-38de-4c27-9471-6dfd703667ee)

### **Open the captured traffic file and given pcap file “dhcp”in Wireshark to answer the following questions.**

**a.Are DHCP messages sent over UDP or TCP?**

![dhcpa](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/0bc30207-5623-40e5-ba64-4d29c33f6195)

**b.Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.**

![dhcpb](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/cf34314c-eb0e-4a57-b7cc-6aa045ee02df)

**c.What is the link-layer (e.g., Ethernet) address of your host?**

![dhcpc](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/b24bcc4c-1d79-49cc-8837-5b98087c96ed)

**d.What values in the DHCP discover message differentiate this message from the DHCP request message?**

DHCP request packet.

![dhcpd1](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/433ba620-77b0-4162-a93b-2a40b86ae98c)

DHCP discover packet

![DHCPd2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/5a30c812-c2eb-419c-bfb2-9880ba3c2e65)


**e.What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?**

![DHCPe](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/5db9a49a-1dcd-474e-8d5f-1ec3824310c5)

The purpose of the transaction id field in DHCP is to differentiate request made by the user. Here first set of Discover/offer/Request/ACK has same transaction id which indicates all four packets deals with same request. The second four set of packets has another Transaction id. This indicates that these packets deals with the request which is different from previous one.

**f.A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.**

 Both client and server use the broadcasting address as the destination address in four(Discover/Offer/Request/ACK) packets. Here address of client is taken as 0:0:0:0 (which means any address) and the broadcasting address is 255:255:255:255.

![DHCPf](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/576c75c9-0ff8-42ae-b7f0-82eccd6a3af4)

![DHCPf2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/d863cb38-28b9-4a54-9d5e-40a1ed340901)

![DHCPf3](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/24362fb5-be51-4215-a70f-62cf0633b31c)

![DHCPf4](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/75e80706-420a-42e6-8f34-89a7566145f8)

**g.What is the IP address of your DHCP server?**

![DHCPg](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/ee4cc368-7e57-4e67-89ab-57357039ab56)

**h.What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.**

![DHCPh](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/0333e822-4cb9-4c9b-b5f4-c185b8f18651)

**i.In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?**


![dhcpi](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/62d52460-7576-447d-9985-3a2d21f6607f)

**j.Explain the purpose of the router and subnet mask lines in the DHCP offer message.**

![dhcpj](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/93b8d61f-5438-4e8a-b6c6-d05e43cde606)

The subnet mask line tells the client which subnet mask it should use.

**k.In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?**


No, the client does not accpet the ip address.

![dhcpk](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/9c79cdc8-b297-457c-8842-17b51fece0e2)

**l.Explain the purpose of the lease time. How long is the lease time in your experiment?**

![dhcpl](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/3caf97b7-9738-46fb-bf27-445a8612c739)

The lease time in my experiment is 1 day. The purpose of this is the amount of time the DHCP server assigns an IP address to a client.

**m.What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?**

A DHCP release message is sent by the client to cancel the lease on an IP address given to it by the DHCP server.


**n.Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.**

![Screenshot_2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/a4d3616f-4f4c-4d16-8b30-845c88711494)


