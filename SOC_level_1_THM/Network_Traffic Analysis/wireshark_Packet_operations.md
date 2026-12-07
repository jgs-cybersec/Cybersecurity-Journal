# Wireshark Packet Operations

## Learning Objectives
- Investigate network traffic captures
- View statistics including summary and protocol details
- Uncover and apply packet filtering principles
-Apply protocol filters
-Apply advanced filtering

## Statistics Menu - Summary
 1. Resolved address===> All IP address and the corresponding host names in the capture file.
    `Statistics===>Resolved address`
    <img width="771" height="587" alt="image" src="https://github.com/user-attachments/assets/6d6e9924-8a14-484c-8d1a-18c065539be7" />
2. Protocol Hierarchy ===> Breaks down all available protocols from the capture file and helps analysts view the protocols in a tree view based on packet counters and percentages.
   `Statistics --> Protocol Hierarchy`
   <img width="837" height="642" alt="image" src="https://github.com/user-attachments/assets/05c0b077-51be-4211-a51c-ef2f2a02e0cd" />
3. Conversations ===> Conversation represents traffic between two specific endpoints.
   This option provides the list of the conversations in five base formats; ethernet, IPv4, IPv6, TCP and UDP.
   `Statistics --> Conversation`
   <img width="876" height="417" alt="image" src="https://github.com/user-attachments/assets/5f340d1e-18e9-4993-b117-1dac3debf043" />
4. Endpoints===>Provides unique information for a single information field (Ethernet, IPv4, IPv6, TCP and UDP).
   Similar to the conversation option.
   `Statistics --> Endpoints`
   <img width="872" height="477" alt="image" src="https://github.com/user-attachments/assets/ffa1e83f-0264-46c5-9fa8-20c9d71d64c4" />

    #### Name Resolution

   Wireshark also supports resolving MAC addresses to human-readable format using the manufacturer name assigned by IEEE.

   Name resolution is not limited only to MAC addresses. Wireshark provides IP and port name resolution options as well.
   However, these options are not enabled by default. Need to activate them through the `Edit --> Preferences --> Name Resolution` menu.

   #### Geolocation mapping

   Wireshark also provides an IP geolocation mapping that helps analysts identify the map's source and destination addresses.

   But this feature is not activated by default and needs supplementary data like the GeoIP database.

   `Edit --> Preferences --> Name Resolution --> MaxMind Database Directories--> Select the file--> ok`

   <img width="890" height="315" alt="image" src="https://github.com/user-attachments/assets/96f6ad32-bb0e-4d64-af90-98f92693e331" />
   

## Statistics Menu - Protocol Details

1. IPv4 and IPv6
   The statistics menu has two options for narrowing the statistics on packets containing a specific IP version.
   `Statistics --> IPvX Statistics--> Select the option that need to be displayed.`
2. DNS
   This option breaks down all DNS packets from the capture file and helps analysts view the findings in a tree view.
   `Statistics --> DNS`
3. HTTP
   This option breaks down all HTTP packets from the capture file and helps analysts view the findings in a tree view.
   `Statistics --> HTTP`  
       
## Packet Filtering

There are two types of filters in Wireshark-

1. Capture Filters ====> This type of filter is used to save only a specific part of the traffic. It is set before capturing traffic and not changeable during the capture.
2. Display Filters ===> This type of filter is used to investigate packets by reducing the number of visible packets, and it is changeable during the capture.

*you cannot capture the event of interest if your capture filter is not matching the specific traffic pattern you are looking for.*

### Capture Filter Syntax

These filters use byte offsets hex values and masks with boolean operators, and it is not easy to understand/predict the filter's purpose at first glance. The base syntax is explained below:

- Scope: host, net, port and portrange.
- Direction: src, dst, src or dst, src and dst,
- Protocol: ether, wlan, ip, ip6, arp, rarp, tcp and udp.
- Sample filter to capture port 80 traffic: `tcp port 80`

`"Capture --> Capture Filters` to see the examples.

### Display Filter Syntax

Sample filter to capture port 80 traffic: `tcp.port == 80`

`Analyze --> Display Filters` to check the examples.

### Comparison Operators

<img width="1212" height="657" alt="image" src="https://github.com/user-attachments/assets/20de0c62-67d1-4d0c-8952-7a41e75b5b8b" />

### Logical operators

<img width="955" height="542" alt="image" src="https://github.com/user-attachments/assets/41959412-82c9-45d4-9252-3cf930d2371a" />

## Protocol Filters

### IP Filters
<img width="1147" height="647" alt="image" src="https://github.com/user-attachments/assets/b2f5d29a-3755-4f2f-b555-b370a7e46985" />

### TCP and UDP Filters
<img width="1196" height="470" alt="image" src="https://github.com/user-attachments/assets/e3fe0e4a-cc1f-432a-bc93-29160a9d8d3b" />

### Application Level Protocol Filters | HTTP and DNS
<img width="1190" height="612" alt="image" src="https://github.com/user-attachments/assets/2d53ac68-069f-4db2-9d7a-aa55d69ec15a" />

- `Analyze --> Display Filter Expression` In-built features for  refering and building filters.


## Advanced Filters

### Filter: "contains"

<img width="852" height="567" alt="image" src="https://github.com/user-attachments/assets/c2ff26f0-ee7e-4e1f-a66c-d89c84f23870" />

### Filter: "matches"

<img width="827" height="562" alt="image" src="https://github.com/user-attachments/assets/436fd33a-0f9d-45c4-afcd-ece9a7fb8a3a" />

### Filter: "in"

<img width="832" height="522" alt="image" src="https://github.com/user-attachments/assets/3d70b385-6835-47a9-8746-2bfe80b1fa3b" />







