# Phishing_Analysis_Tools

## Identifying Artifacts

When analyzing a suspicious or malicious email, first goal is to collect key artifacts that can help determine its legitimacy and intent. These artifacts provide the foundation for deeper investigation.

### Header artifacts

Take note of the following points while analyzing email. : 

1. Sender email address: Where did the email originate from?
2. Sender IP address: What is the source IP, and what does a reverse lookup reveal?
3. Email subject line: Does it contain urgency or a call to action?
4. Recipient email address: Who is the intended recipient (To/CC/BCC)?
5. Reply-To email address: Where are responses being directed?
6. Date and time: When was the email sent?

Reverse lookup===> checking the identity of the person by using IP or Phone number etc.

### Body Analysis

Next comes the email body, which has its own set of artifacts to be aware of: 

1. URLs and hyperlinks: Identify all links and expand shortened URLs to reveal their true destination
2. Attachment name(s): What files are included, and do their names or extensions appear suspicious
3. Attachment hash: Generate a hash value for threat intelligence lookups
