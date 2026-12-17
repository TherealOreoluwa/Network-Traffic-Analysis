# Reproduction Commands

Run these only in your own lab environment or on systems you are authorised to test. The examples generate traffic to public test services; do not broaden captures to unrelated traffic.

## Identify interfaces

```bash
tshark -D
ip -br addr
ip route
```

The practical session selected `eth1` because the default route used that interface.

## 1. DNS

Terminal 1:
```bash
sudo tshark -i eth1 -f "udp port 53" -a duration:30 -w /tmp/dns-analysis.pcapng
```

Terminal 2, while capture is running:
```bash
nslookup example.com
```

Inspect:
```bash
sudo tshark -r /tmp/dns-analysis.pcapng -Y dns
sudo tshark -r /tmp/dns-analysis.pcapng -Y dns -V
```

## 2. TCP handshake

Terminal 1:
```bash
sudo tshark -i eth1 -f "tcp port 443" -a duration:30 -w /tmp/tcp-handshake-verified.pcapng
```

Terminal 2, while capture is running:
```bash
curl -I https://example.com
```

Inspect:
```bash
sudo tshark -r /tmp/tcp-handshake-verified.pcapng -Y "tcp.port == 443" -T fields -e frame.number -e ip.src -e ip.dst -e tcp.flags
```

## 3. TLS handshake

Terminal 1:
```bash
sudo tshark -i eth1 -f "tcp port 443" -a duration:30 -w /tmp/tls-analysis.pcapng
```

Terminal 2, while capture is running:
```bash
curl -I https://example.com
```

Inspect Server Hello:
```bash
sudo tshark -r /tmp/tls-analysis.pcapng -Y "tls.handshake.type == 2" -V | grep -i -E "Version:|Supported Version"
```

Inspect Client Hello:
```bash
sudo tshark -r /tmp/tls-analysis.pcapng -Y "tls.handshake.type == 1" -V | grep -i -E "Version:|Supported Version|Server Name"
```

## 4. HTTP

Terminal 1:
```bash
sudo tshark -i eth1 -f "tcp port 80" -a duration:30 -w /tmp/http-analysis.pcapng
```

Terminal 2, while capture is running:
```bash
curl -v http://neverssl.com/
```

Inspect:
```bash
sudo tshark -r /tmp/http-analysis.pcapng -Y http
sudo tshark -r /tmp/http-analysis.pcapng -Y http -T fields -e frame.number -e ip.src -e ip.dst -e http.request.method -e http.request.uri -e http.response.code
```

## File ownership and verification

If a capture was created with sudo:
```bash
sudo chown kali:kali /tmp/<capture-file>.pcapng
```

Move it into the project directory:
```bash
mv /tmp/<capture-file>.pcapng ~/cybersecurity-portfolio/
```

Check the final files:
```bash
find ~/cybersecurity-portfolio -maxdepth 2 -type f -printf '%p %s bytes\n'
```

Re-read each file and confirm its contents before publishing:
```bash
tshark -r ~/cybersecurity-portfolio/dns-analysis.pcapng -Y dns
tshark -r ~/cybersecurity-portfolio/tcp-analysis/tcp-handshake-verified.pcapng -Y "tcp.port == 443" -T fields -e frame.number -e ip.src -e ip.dst -e tcp.flags
tshark -r ~/cybersecurity-portfolio/tls-analysis.pcapng -Y tls.handshake
tshark -r ~/cybersecurity-portfolio/http-analysis.pcapng -Y http
```

Do not publish captures until you have checked them for unrelated personal traffic, credentials, authentication tokens or other sensitive information.
