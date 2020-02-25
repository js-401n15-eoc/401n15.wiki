## TCP Servers
- use EventEmitter instance for objects that emit events (controls asynchronous events)
- EEs can be registered as listeners for events

## OSI (Open Systems Interconnection) Model
- developed in the 1980s as a seven layer model
- describes the different processes in computer networking

![OSI Model Picture](https://www.cloudflare.com/img/learning/ddos/what-is-a-ddos-attack/osi-model-7-layers.svg)

7: Application	(HTTP, IMAP, POP, SSH)
6: Presentation	(Strings encoded with null terminated strings vs Strings defined by an Integer Length)
5: Session (NetBios and Remote Procedure Protocol (RPC))
4: Transport (TCP and UDP)
3: Network (IP and ICMP)
2: Data Link (Ethernet and IEEE 802.11 wireless LAN)
1: Physical (USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem)

## Internet Protocol Suite
Application: Provides high level data exchange for use in user application development	(HTTP, SMTP, FTP, DHCP)
Transport: Provides process to process data exchange (TCP, UDP, µTP)
Internet: Maintains computer addressing and identification and manages packet routing (IPv4, IPv6, ICMP)
Link layer: Used to move packets between two different hosts (MAC, ARP, DSL, Ethernet)

## TCP (Transmission Control Protocol)
- used by application layer protocols in Internet Protocol Suite
- creates two way communication between two hosts and provides reliable by streams between apps
Byte 0: 16 bit Source port
Byte 3: 16 bit Destination port
Byte 4: 32 bit Sequence number
Byte 8: 32 bit Acknowledgement number
Byte 12: 4 bit Data Offset, NS flag, and 3 undefined bits
Byte 13: CWR, ECE, URG, ACK, PSH, RST, SYN, and FYN flags (9 bits total)
Byte 14: 16 bit Window size
Byte 16: 16 bit Checksum
Byte 18: 16 bit Urgent pointer
Byte 20: variable 0 to 320 bit Options

[OSI Model Explained Video](https://www.youtube.com/watch?v=vv4y_uOneC0)
[TCP Handshakes Explained](https://www.youtube.com/watch?v=xMtP5ZB3wSk)