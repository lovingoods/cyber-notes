# OSI Model

## What is the OSI Model?

The OSI (Open Systems Interconnection) Model is a conceptual framework that describes how data travels from one device to another across a network.

Instead of treating communication as one complicated process, the OSI model divides it into seven layers.

---

## Why is it important?

The OSI model helps engineers:

- Troubleshoot network problems
- Understand how protocols interact
- Identify where communication failures occur
- Design scalable networks

---

## The 7 Layers

| Layer | Name | Example |
|-------|------|---------|
| 7 | Application | HTTP, HTTPS, FTP |
| 6 | Presentation | SSL/TLS, JPEG |
| 5 | Session | NetBIOS |
| 4 | Transport | TCP, UDP |
| 3 | Network | IP, ICMP |
| 2 | Data Link | Ethernet, MAC |
| 1 | Physical | Cable, Fiber, Wireless |

---

## Real-world Example

Opening https://google.com

Application
↓

HTTPS

↓

TCP

↓

IP

↓

Ethernet

↓

Network Cable

↓

Internet

---

## Troubleshooting Example

Problem:
Cannot access websites.

Possible Layer:

Layer 1
- Cable unplugged

Layer 2
- Switch issue

Layer 3
- Wrong IP

Layer 4
- Firewall blocks TCP 443

Layer 7
- Browser issue

---

## Packet Tracer Practice

Topology

PC
↓

Switch
↓

Router
↓

Server

Tasks

- Configure IP addresses
- Test Ping
- Verify HTTP access

---

## What I Learned

Today I learned that:

- OSI is a troubleshooting model.
- Data is encapsulated as it moves down the layers.
- Each layer has a specific responsibility.
- Network engineers often use the OSI model to isolate problems efficiently.

---

## Interview Notes

Q: Which OSI layer does IP belong to?

A:
Layer 3

---

Q: Which layer uses MAC addresses?

A:
Layer 2

---

Q: TCP belongs to which layer?

A:
Layer 4

---

Q: Which protocol is connectionless?

A:
UDP

---

Q: DNS belongs to which layer?

A:
Application Layer

```text
+-------------------------+
| 7 Application           |
+-------------------------+
| 6 Presentation          |
+-------------------------+
| 5 Session               |
+-------------------------+
| 4 Transport (TCP/UDP)   |
+-------------------------+
| 3 Network (IP)          |
+-------------------------+
| 2 Data Link (MAC)       |
+-------------------------+
| 1 Physical              |
+-------------------------+
```
## My Understanding

Before studying networking, I thought data simply "went through the Internet."

After learning the OSI model, I now understand that every message is encapsulated layer by layer before transmission.

When troubleshooting a network issue, checking each layer systematically helps identify the root cause more efficiently.
