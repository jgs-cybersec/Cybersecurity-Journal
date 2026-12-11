# Wireshark Traffic Analysis

## Nmap scans

### TCP Connect Scan

#### TCP flag Filters

- SYN: `tcp.flags.syn == 1`
- ACK: `tcp.flags.ack == 1`
- RST: `tcp.flags.reset == 1`
- FIN: `tcp.flags.fin == 1`
- SYN+ACK: `tcp.flags == 18 or (tcp.flags.syn == 1) and (tcp.flags.ack == 1)`
- RST+ACK:`tcp.flags == 20 or (tcp.flags.reset == 1) and (tcp.flags.ack == 1)`

1. TCP Connect Scan (-sT):
Completes the three-way handshake.
Used by non-privileged users (no root access required).
TCP traffic shows a larger window size (usually > 1024 bytes).
Identified by the filter: `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size > 1024`.

2. SYN Scan (-sS):
Doesn’t complete the handshake (half-open scan).
Used by privileged users (root required).
Typically has smaller window sizes (<= 1024 bytes).
Identified by the filter: `tcp.flags.syn==1 and tcp.flags.ack==0 and tcp.window_size <= 1024`.

3. UDP Scan (-sU):
No handshake required.
Closed UDP ports return ICMP error messages (Type 3, Code 3).
Identified by the filter: `icmp.type==3 and icmp.code==3`.

####  How to Detect Patterns in Wireshark:
- For TCP Connect Scans, look for SYN packets without ACK and with a large window size.
- For SYN Scans, look for SYN packets without ACK and a smaller window size.
- For UDP Scans, check for ICMP Type 3 (Destination Unreachable, Port Unreachable) messages indicating closed UDP ports.

##### Which UDP port in the 55-70 port range is open?

UDP scans receive a error message when the UDP port is closed, but unfortunately there is no response for ports that are open. This is why seeing this in the traffic is a bit more difficult. `udp.port in {55 .. 70}`

## ARP Protocol

- ARP (Address Resolution Protocol) enables devices to identify themselves on a local  network by mapping IP addresses to MAC addresses.
- It is not secure, not routable, and lacks authentication.

### ARP Poisoning (MITM Attack)

- Attackers send malicious ARP packets to manipulate the IP-to-MAC table, intercepting traffic.
- Tools exist for ARP attacks, but they can be detected with Wireshark and ARP analysis knowledge.

### ARP Packet AnalysisTrack Uptime

- Legitimate ARP traffic consists of request/response, announcements, and gratuitous packets.
- Suspicious behavior includes:
   1. Duplicate ARP responses (conflicting MAC addresses for the same IP).
   2. ARP flooding (excessive ARP requests from a single MAC).

### Wireshark Filters for Detection

- `arp.opcode == 1` (ARP requests)
- `arp.opcode == 2` (ARP responses)
- `arp.duplicate-address-detected or arp.duplicate-address-frame` -> Possible ARP poisoning detection
- `((arp) && (arp.opcode == 1)) && (arp.src.hw_mac == target-mac-address)` -> Possible ARP flooding from detection:
