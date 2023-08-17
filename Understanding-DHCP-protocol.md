### **Begin by opening the Windows Command Prompt application. Type “ipconfig /release”.**

![dhcp1](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/414a8e1a-8797-4435-84af-e9d01a6a154c)

**Now go back to the Windows Command Prompt and enter “ipconfig /renew”.**

![dhcp2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/92d7fcef-38de-4c27-9471-6dfd703667ee)

### **Open the captured traffic file and given pcap file “dhcp”in Wireshark to answer the following questions.**

a.Are DHCP messages sent over UDP or TCP?

![dhcpa](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/0bc30207-5623-40e5-ba64-4d29c33f6195)

b.Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.

![dhcpb](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/cf34314c-eb0e-4a57-b7cc-6aa045ee02df)

c.What is the link-layer (e.g., Ethernet) address of your host?

![dhcpc](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/b24bcc4c-1d79-49cc-8837-5b98087c96ed)

d.What values in the DHCP discover message differentiate this message from the DHCP request message?

DHCP request packet.

![dhcpd1](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/433ba620-77b0-4162-a93b-2a40b86ae98c)

DHCP discover packet

![DHCPd2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/5a30c812-c2eb-419c-bfb2-9880ba3c2e65)


e.What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?

![DHCPe](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/5db9a49a-1dcd-474e-8d5f-1ec3824310c5)

The purpose of the transaction id field in DHCP is to differentiate request made by the user. Here first set of Discover/offer/Request/ACK has same transaction id which indicates all four packets deals with same request. The second four set of packets has another Transaction id. This indicates that these packets deals with the request which is different from previous one.

f.A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.

 Both client and server use the broadcasting address as the destination address in four(Discover/Offer/Request/ACK) packets. Here address of client is taken as 0:0:0:0 (which means any address) and the broadcasting address is 255:255:255:255.

![DHCPf](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/576c75c9-0ff8-42ae-b7f0-82eccd6a3af4)

![DHCPf2](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/d863cb38-28b9-4a54-9d5e-40a1ed340901)

![DHCPf3](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/24362fb5-be51-4215-a70f-62cf0633b31c)

![DHCPf4](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/75e80706-420a-42e6-8f34-89a7566145f8)

g.What is the IP address of your DHCP server?

![DHCPg](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/ee4cc368-7e57-4e67-89ab-57357039ab56)

h.What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.

![DHCPh](https://github.com/aakashraajkumar/Internet-protocol-task-5/assets/73184652/0333e822-4cb9-4c9b-b5f4-c185b8f18651)

i.







