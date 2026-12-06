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
