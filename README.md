# 🛰️ Network & Subnet Design — Final Lab Project

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white) ![IPv4](https://img.shields.io/badge/IPv4-%2F27%20subnetting-4c1)

Final project for **INT205 Fundamentals of Data Communications and Networking** (Ajman University, Spring 2026): design a multi-router network, subnet its address space, and configure and test it in **Cisco Packet Tracer**.

## 🧩 The design

![Network topology with four routers, switches and PCs](images/topology.png)

- Address space `10.102.127.0` split into **6 subnets** with a **/27** mask (`255.255.255.224`), 30 usable hosts each
- **4 routers** (R0–R3) linked over serial connections, with switches and PCs on the LAN segments
- Full addressing plan for every router, switch and PC interface

| Subnet | Network address | Usable range | Broadcast |
|--------|-----------------|--------------|-----------|
| 0 | 10.102.127.0 | .1 – .30 | 10.102.127.31 |
| 1 | 10.102.127.32 | .33 – .62 | 10.102.127.63 |
| 2 | 10.102.127.64 | .65 – .94 | 10.102.127.95 |
| 3 | 10.102.127.96 | .97 – .126 | 10.102.127.127 |
| 4 | 10.102.127.128 | .129 – .158 | 10.102.127.159 |
| 5 | 10.102.127.160 | .161 – .190 | 10.102.127.191 |

## 📁 Contents

- [`network-design-report.pdf`](network-design-report.pdf): project report with the subnet and addressing tables ([Word version](network-design-report.docx))
- [`network-design.pkt`](network-design.pkt): the network topology; open it with [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer)

## 🔗 Related

- [Course lab sheets](https://github.com/okhkula/Fund.-of-data-comm.-and-network)

## 📄 License

See [LICENSE](LICENSE).
