# Network Traffic Analysis-Wireshark

- Network Traffic Analysis (NTA) is a process that encompasses capturing, inspecting, and analyzing data as it flows in a network. 
- Its goal is to have complete visibility and understand what is communicated inside and outside the network.
- It is important to stress that NTA is not a synonym for the tool Wireshark.
- It is more than that: It is a combination of correlating several logs, deep packet inspection, and network flow statistics with specific outlined goals.

## Wireshark

Wireshark is an open-source, cross-platform network packet analyser tool capable of sniffing and investigating live traffic and inspecting packet captures (PCAP).

Sniffing===> Capturing

There are multiple purposes for its use:

1. Detecting and troubleshooting network problems, such as network load failure points and congestion.
2. Detecting security anomalies, such as rogue hosts, abnormal port usage, and suspicious traffic.
3. Investigating and learning protocol details, such as response codes and payload data.

*Wireshark is not an Intrusion Detection System (IDS).*

*It only allows analysts to discover and investigate the packets in depth. It also doesn't modify packets; it reads them. Hence, detecting any anomaly or network problem highly relies on the analyst's knowledge and investigation skills.*

### Colouring Packets

Permanent Coloring: View===> colouring rules. Check or uncheck the colour already provided.
Temporary Colouring: view===> Conversation Filter

### Merging files in Wireshark

Can merge two files in Wireshark by following the path, File===>merge==> select file===>OK. 

Then file==> save for keeping the merged file.

### Details of the pcap files

1. Statistics===> Capture file properties
2. Click on the Left bottom pcap icon{A Pen and book icon}

### Packet Dissection

Packet dissection is also known as protocol dissection, which investigates packet details by decoding available protocols and fields.

The 7 layers of OSI model(starting from physical layer to application layer) is explained in the packet detail list. 

### GO tab

Used to go to a specific packet. Eg: packet number 21.

GO===>Go to Packet

- Mark certain packet by Right click and marking it.
- Edit====> Find Packet===> select the type{String, filter, hex, Regular expression}==> type the corresponding detail using to find the packet
- Packet comment: edit===>packet comments


### Packet Filtering

#### Apply as filter
This is the most basic way of filtering traffic. While investigating a capture file, you can click on the field you want to filter and use the "right-click menu" or "Analyse --> Apply as Filter" menu to filter the specific value. 

Apply as filter===> filter specific value.

Eg: `tcp.dstport == 80`

#### Conversation filter

To filter by using more than 1 value.

Eg: `ip.addr eq 44.228.249.3 and ip.addr eq 10.10.57.178`

#### Apply as column

To add a value as column in the packet list panel."right-click menu" or "Analyse --> Apply as Column"

#### Follow Stream

It is possible to reconstruct the streams and view the raw traffic as it is presented at the application level.right-click menu" or "Analyse --> Follow TCP/UDP/HTTP Stream" menu to follow traffic streams.

#### Filter By Protocol Name or Port
There are two basic ways to filter based on a specific protocol: by protocol name and by protocol port number.

To filter by protocol port number, you can use the structure `tcp.port == <port number>` or `udp.port == <port number>`

#### Filter By IP
When analyzing a packet capture, there is often a need to filter for a specific IP. To filter for a specific IP, you can use the structure `ip.addr == <IP address>`.
