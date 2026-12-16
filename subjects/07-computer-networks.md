# Computer Networks

[← Home](../README.md) · Part A weight: **7.5%**

## Checklist

- [ ] OSI and TCP/IP layers
- [ ] Switching, LANs, MAC
- [ ] IPv4 and IPv6
- [ ] Subnetting and CIDR
- [ ] Routing
- [ ] TCP, UDP, flow and congestion control
- [ ] Application protocols

## Quick notes

- Layers: switch = data link, router = network, TCP/UDP = transport.
- Usable IPv4 hosts in /n (n ≤ 30) = 2^(32−n) − 2.
- TCP handshake: SYN, SYN-ACK, ACK.
- ARP maps IP to MAC; DNS maps names to IP. HTTP 80, HTTPS 443, DNS 53, SSH 22.

## Common traps

- Flow control protects the receiver; congestion control protects the network
- UDP gives no delivery or ordering guarantee
- IPv6 addresses are 128 bits

## Practice

**Q1. Usable hosts in a /26?**

- A) 30
- B) 62
- C) 64
- D) 126

<details><summary>Answer</summary>

**B.** 2^6 − 2.

</details>

**Q2. A router works mainly at which layer?**

- A) Physical
- B) Data link
- C) Network
- D) Session

<details><summary>Answer</summary>

**C.** It forwards by IP address.

</details>

**Q3. Which protocol suits live voice best?**

- A) TCP
- B) UDP
- C) FTP
- D) SMTP

<details><summary>Answer</summary>

**B.** Low delay matters more than retransmission.

</details>

**Q4. 192.168.1.130/25 belongs to network:**

- A) 192.168.1.0
- B) 192.168.1.64
- C) 192.168.1.128
- D) 192.168.1.129

<details><summary>Answer</summary>

**C.** /25 splits at 128.

</details>

## Resources

- [Kurose and Ross resources](https://gaia.cs.umass.edu/kurose_ross/)
- [Gate Smashers](https://www.youtube.com/@GateSmashers)
- [Practice MCQs](https://nsctexam.com/nsct-mcqs/networks-cloud/)
