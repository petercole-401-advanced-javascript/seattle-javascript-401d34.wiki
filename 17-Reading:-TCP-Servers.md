[Home](https://github.com/petercole-401-advanced-javascript/seattle-javascript-401d34/wiki)

# 17 Reading: TCP Servers

## Event Queues
- EventEmitters that are called end up in the queue and they work great for asynchronous events
- They can emit events and pass the listener's data
- Best way is to have a server hub which receives all inbound messages, scrubs the content, and then broadcasts those messages to connected subscribers

## OSI Model
- 1970s, computers could talks to eachother
- 1980s, Open Systems Interconnection Reference Model was born as a seven layer model

| # | Layer | Protocol Data Unit | Function | Examples |
| ------------- |:-------------:|:-----:|:------------- | -------------:|
| 7 | Application | Data | Height Level APIs | HTTP, IMAP, POP, SSH |
| 6 | Presentation | Data | Data translating, including encryption, character encoding, and compression | Strings encoded with null terminated strings vs Strings defined by an Integer Length |
| 5 | Session | Data | Manages a session though passing data back and fourth | NetBios and Remote Procedure Protocol (RPC) |
| 4 | Transport | Segment / Datagram | Reliable transmission of data between points on a network | TCP and UDP |
| 3 | Network | Packet | Managing the network through addressing, routing, and traffic control | IP and ICMP |
| 2 | Data Link | Frame | Reliable transmission of frames between to physical layer nodes | Ethernet and IEEE 802.11 wireless LAN |
| 1 | Physical | bit | Transmission and reception of raw data streams over a physical medium | USB, Bluetooth, Ethernet physical layer, SMB, Telephone network modem |

## Internet Protocol Suite
- 

## TCP ([official](https://www.ietf.org/rfc/rfc793.txt))
- TCP HEADER
- Connection Establishment
- Connection Termination

## Resources
- [youtube for OSI](https://www.youtube.com/watch?v=vv4y_uOneC0)
- [youtube for TCP handshakes](https://www.youtube.com/watch?v=xMtP5ZB3wSk)
- [what is the OSI model](https://www.cloudflare.com/learning/ddos/glossary/open-systems-interconnection-model-osi/)
- [what is TCP?](https://searchnetworking.techtarget.com/definition/TCP)
- [code for building a TCP server](https://techbrij.com/node-js-tcp-server-client-promisify)
