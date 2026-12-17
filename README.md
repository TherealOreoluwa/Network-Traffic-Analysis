# Network Traffic Analysis and Protocol Security Assessment

**Author:** Oreoluwa Adesina  
**Environment:** Kali Linux  
**Primary tool:** TShark  
**Capture format:** PCAPNG

## Overview

This portfolio project documents four controlled practical exercises using TShark:

1. DNS traffic capture and analysis
2. TCP three-way handshake analysis
3. TLS handshake and metadata analysis
4. HTTP request and response inspection

The project demonstrates interface selection, capture filters, packet capture, display filters, field extraction and protocol interpretation.

## Verified observations

### DNS
The supplied practical output showed an A query/response and an AAAA query/response for `example.com`, using client `192.168.247.130` and resolver `192.168.247.2`. The displayed A response included `104.20.23.154` and `172.66.147.243`; the AAAA response included `2606:4700:10::6814:179a` and `2606:4700:10::ac42:93f3`.

**Evidence note:** The original DNS capture was recreated after the earlier file could not be found. Re-run the verification commands against the final file before public release.

### TCP
The captured output showed the first three packets with flags `0x0002` (SYN), `0x0012` (SYN, ACK), and `0x0010` (ACK), consistent with the TCP three-way handshake. The displayed endpoints were `192.168.247.130` and `104.20.23.154`.

### TLS
The Client Hello showed SNI `example.com` and supported versions TLS 1.2 and TLS 1.3. The Server Hello Supported Version extension showed TLS 1.3 (`0x0304`). The legacy version field `0x0303` must not be interpreted by itself as proof that TLS 1.2 was negotiated.

### HTTP
The capture output showed `GET / HTTP/1.1` from `192.168.247.130` to `100.20.100.155`, followed by `HTTP/1.1 200 OK`.

## Repository layout

```text
network-traffic-analysis/
├── README.md
├── report/
│   └── Network_Traffic_Analysis_Report.pdf
├── captures/
│   ├── dns-analysis.pcapng
│   ├── tcp-handshake-verified.pcapng
│   ├── tls-analysis.pcapng
│   └── http-analysis.pcapng
├── screenshots/
│   ├── dns/
│   ├── tcp/
│   ├── tls/
│   └── http/
└── docs/
    └── Reproduction_Commands.md
```

## Tools and commands

See [`docs/Reproduction_Commands.md`](docs/Reproduction_Commands.md) for the command sequence used in the lab.

## Scope and limitations

This is a learning-lab project, not a production penetration test or formal network audit. Findings are limited to the traffic observed in the supplied practical outputs. IP addresses and DNS answers are time-dependent. The report does not claim exploitation, vulnerability discovery, performance benchmarking or proof of production security.

The report was prepared from the terminal outputs and screenshots supplied during the practical sessions. The current PCAPNG files reside on the author's Kali machine and must be copied into `captures/` after inspecting them for unrelated private traffic, credentials, tokens or other sensitive data.

## Author

Oreoluwa Adesina  
GitHub: https://github.com/TherealOreoluwa


## Final capture-file validation

The four PCAPNG files were included in the delivered evidence archive and checked for valid PCAPNG block structure. Each file contained a Section Header Block, an Interface Description Block, the expected Enhanced Packet Blocks, and a matching block-length trailer throughout.

| Capture | Size | Packet blocks |
|---|---:|---:|
| DNS (`dns-analysis.pcapng`) | 852 bytes | 4 |
| TCP (`tcp-handshake-verified.pcapng`) | 10,892 bytes | 29 |
| TLS (`tls-analysis.pcapng`) | 10,784 bytes | 28 |
| HTTP (`http-analysis.pcapng`) | 8,164 bytes | 11 |

The counts match the practical-session outputs. Protocol-level findings in this project are based on the TShark outputs and screenshots provided during the practical sessions. This package validation confirms the PCAPNG file structure and packet-block counts; it is not a fresh full protocol decode using TShark on the packaging computer.

## Screenshots

The screenshot folders are provided as destinations for the original terminal screenshots. Add the relevant screenshots before publishing if you want the repository to include visual evidence. No screenshot files were present in the uploaded archive.

## Public-release checklist

- Review each capture in Wireshark/TShark for unrelated traffic.
- Check for credentials, tokens, personal data, or traffic belonging to other users.
- Add the original practical screenshots to `screenshots/`.
- Confirm the report and README reflect any changes made during final review.
