# Wireshark Packet Operations

## Learning Objectives
- Investigate network traffic captures
- View statistics including summary and protocol details
- Uncover and apply packet filtering principles
-Apply protocol filters
-Apply advanced filtering

## Statistics Menu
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
   



