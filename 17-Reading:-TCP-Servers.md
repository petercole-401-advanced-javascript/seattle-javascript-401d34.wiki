[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 17 Reading: TCP Servers
[source](https://codefellows.github.io/code-401-javascript-guide/curriculum/class-17/DISCUSSION.html)

## Event Queues
- EventEmitters that are called end up in the queue and they work great for asynchronous events
- They can emit events and pass the listener's data
- Best way is to have a server hub which receives all inbound messages, scrubs the content, and then broadcasts those messages to connected subscribers

## OSI Model
- 1970s, computers could talks to eachother
- 1980s, Open Systems Interconnection Reference Model was born as a seven layer model

| # | Layer | Protocol Data Unit | Function | Examples |
| ------------- |:-------------:|:-----:|:------------- | :------------- |
| 7 | Application | Data | Height Level APIs | HTTP, IMAP, POP, SSH |
| 6 | Presentation | Data | Data translating, including encryption, character encoding, and compression | Strings encoded with null terminated strings vs Strings defined by an Integer Length |
| 5 | Session | Data | Manages a session though passing data back and fourth | NetBios and Remote Procedure Protocol (RPC) |
| 4 | Transport | Segment / Datagram | Reliable transmission of data between points on a network | TCP and UDP |
| 3 | Network | Packet | Managing the network through addressing, routing, and traffic control | IP and ICMP |
| 2 | Data Link | Frame | Reliable transmission of frames between to physical layer nodes | Ethernet and IEEE 802.11 wireless LAN |
| 1 | Physical | bit | Transmission and reception of raw data streams over a physical medium | USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem |

## Internet Protocol Suite
| Layer | Function | Examples |
| --- | :--- | :---|
| Application | Provides high level data exchange for use in user application development | HTTP, SMTP, FTP, DHCP |
| Transport | Provides process to process data exchange | TCP, UDP, µTP |
| Internet | Maintains computer addressing and identification and manages packet routing | IPv4, IPv6, ICMP |
| Link Layer | Used to move packets between two different hosts | MAC, ARP, DSL, Ethernet |

## TCP ([official](https://www.ietf.org/rfc/rfc793.txt))
- TCP HEADER
`Byte 0: Source port
Byte 3: Destination port
Byte 4: Sequence number
Byte 8: Acknowledgement number
Byte 12: Data Offset, NS flag, and 3 undefined bits
Byte 13: CWR, ECE, URG, ACK, PSH, RST, SYN, and FYN flags
Byte 14: Window size
Byte 16: Checksum
Byte 18: Urgent pointer
Byte 20: Options`

- Connection Establishment
  - client sends a SYN packet with an random initial sequence number
  - server sends a SYN-ACK packet with the acknowledgment number set to one more than the initial sequence number
  - client responds with an ACK and an acknowledgment number incremented by one
- Connection Termination
  - one end sends a FIN Segment
  - the other sends an ACK segment followed by a FIN segment
  - the first end will then respond with an ACK segment

## Resources
- [youtube for OSI](https://www.youtube.com/watch?v=vv4y_uOneC0)
- [youtube for TCP handshakes](https://www.youtube.com/watch?v=xMtP5ZB3wSk)
- [what is the OSI model](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [what is TCP?](https://searchnetworking.techtarget.com/definition/TCP)
- [code for building a TCP server](https://techbrij.com/node-js-tcp-server-client-promisify)
