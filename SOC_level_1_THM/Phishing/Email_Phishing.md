# Email Phising

### Objectives
-Identify common social engineering tactics used in phishing
-Analyze red flags contained within phishing emails
-Detect link manipulation and tracking pixels
-Deconstruct credential harvesting and attachment manipulation

## Email Header Analysis

### Phishing Techniques Used

-Spoofed email address: Mimicking a trusted service to gain immediate credibility
-URL shortening: Using redirection services to hide the true destination of a link
-Branded HTML: Impersonating legitimate corporate imagery to create a sense of authenticity


Attention-grabbing subject line: The subject line uses  to create a sense of urgency.
From address: This is an immediate red flag as the sender details service@paypal.com do not match the actual address gibberish@sultanbogor.com
To address: This is an unusual email recipient address and not a normal Yahoo domain

## Email Body Analysis

Never interact with buttons or links without first confirming exactly where they lead. Check the raw source or Inspect to check where the button takes when it is clicked.

## Shady attachment

### Phishing Techniques Used

-Spoofed email address: The sender's display name is set to Netllx billing to appear legitimate

-Sense of urgency: Using a suspended account notification to pressure the victim into acting quickly

-Brand impersonation: Utilizing HTML templates and logos to mimic Netflix billing

-Poor grammar and typos: Noticeable misspellings of Netflix

-Attachments: Using a file attachment rather than a direct link to hide the malicious URL


### Email Body and Attachment Analysis


<img width="1397" height="555" alt="image" src="https://github.com/user-attachments/assets/de003113-1925-47ab-a3d9-2c0e4de4ba04" />

Taking a look at the email body, we can see that the user is informed that there is an issue with their billing information. In order to update their account, they must open the attached PDF file. The attachment contains an embedded link titled Update Payment Account which directs to a URL not associated with a legitimate Netflix domain.

1. The use of an atypical phone number format is a red flag
2. Using a legitimate Netflix help center domain to build a false sense of trust

## how attackers use BCC fields and spoofed domains to hide the true recipient list while leveraging a sense of urgency to trick the user into opening a malicious file?

Utilizes a completely blank email body, and relies solely on a suspicious attachment.

### Phishing Techniques Used

-Spoofed email address: The sender's display name is set to Apple Support

-Recipient is BCCed: The victim is not directly sent the email

-Urgency: Relies on the use of Action Required and a fake purchase notification

-Poor grammar and typos: Noticeable spelling errors within the email header

-Attachments: The email contains a .dot file (Microsoft Word Template), which is an unusual format for a receipt


<img width="1402" height="220" alt="image" src="https://github.com/user-attachments/assets/d83d9ec0-f7cc-4ba8-9cac-90f0b7f2fcac" />

1. Email subject: The recipient is told they must act quickly to resolve an unauthorized purchase, creating a false sense of urgency
2. From address: The display name, Apple Support, does not match the user and domain. There are also typos in the From and To addresses
3. Blind Carbon Copy: The recipient was not directly emailed, instead Blind Carbon Copied (BCC)
4. Attachments: An Excel document that triggers executable code upon opening (.xlsx)

### Analyzing the Attachment


<img width="1087" height="545" alt="image" src="https://github.com/user-attachments/assets/5957464e-504c-49a0-b4d5-4d4fee79e0ab" />

The body of the email is completely blank==> Suspicious. The only content present is an attachment in the form of a .dot file(Microsoft word template)

When the user interacts with the large image embedded in the document, they are redirected to a phishing site.

Although the URL includes familiar terms like apps and ios to appear legitimate, its excessive length and complexity are strong indicators of a malicious redirection attempt.



