<img width="410" height="410" alt="image" src="https://github.com/user-attachments/assets/3e390d31-f64b-40c8-9e32-cf2cd13ceb5b" />


# Email Analysis (Phishing)

## 📌 Scenario
CoCanDa, a planet known as 'The Heaven of the Universe' has been having a bad year. A series of riots have taken place across the planet due to the frequent abduction of citizens, known as CoCanDians, by a mysterious force. CoCanDa’s Planetary President arranged a war-room with the best brains and military leaders to work on a solution. After the meeting concluded the President was informed his daughter had disappeared. CoCanDa agents spread across multiple planets were working day and night to locate her. Two days later and there’s no update on the situation, no demand for ransom, not even a single clue regarding the whereabouts of the missing people. On the third day a CoCanDa representative, an Army Major on Earth, received an email.
Challenge Link: https://blueteamlabs.online/home/challenge/the-planets-prestige-e5beb8e545

## Tools Required
- Text Editor: Notepad++ (Windows) or any text editor
- Hex Editor: HxD or similar
- Archive Tool: 7-Zip or WinRAR
- Decoding Tool: CyberChef (https://gchq.github.io/CyberChef/)
- File Signature Reference: Gary Kessler's File Signatures (https://www.garykessler.net/library/file_sigs.html)
- Metadata Analysis: ExifTool
- Optional: Square X File Viewer (for viewing Excel files safely)
----

🧩Step 1 — Extract the Email
Navigate to the challenge page on Blue Team Labs Online
- Click "Start Challenge"
- Download the challenge file
- Password for extraction: `btlo` (lowercase)
<img width="553" height="86" alt="image" src="https://github.com/user-attachments/assets/88b8df4d-0142-4114-993c-4438b7b11156" />
<img width="553" height="364" alt="Screenshot 2025-11-30 021936" src="https://github.com/user-attachments/assets/612efe2b-d813-46b8-8d50-3a9abf8a3bf6" />

📨 Step 2 — Analyze Email Headers
- Open the Email File
- Open with your text editor (Notepad++)
Key fields to examine:
- Delivered-To: `themajor@gmail.com` (recipient)
- Return-Path: Where bounce-backs go
- Authentication Results: SPF, DKIM, DMARC status
- From: Sender information
- Reply-To: Where replies will be sent
- Subject: Email subject line
- Date: When email was sent/received
<img width="553" height="978" alt="image" src="https://github.com/user-attachments/assets/b9a35c69-af8d-46f9-9adc-1307d3a3cc9e" />
<img width="553" height="871" alt="image" src="https://github.com/user-attachments/assets/694169e6-5ba0-45ca-a830-fe5079ce5bca" />

Important Observations:
- SPF status: FAIL
- From domain: `microapple.com`
- Reply-To domain: `pasteo.com` (different from From!)
- Email service used: Look for X-headers or Received fields

🧾 Step 3 — Decode Base64 Content
- Locate the first content boundary
- Find the `Content-Transfer-Encoding: base64` section
- Copy the base64 encoded text
- Open CyberChef (https://gchq.github.io/CyberChef/)
- Drag "From Base64" operation to the recipe
- Paste the encoded text into the Input panel
- View the decoded message in the Output panel
- Save the output as `email_body.txt`
<img width="553" height="568" alt="image" src="https://github.com/user-attachments/assets/1d883a43-b2c2-4b78-9339-5ffbc3f6959d" />
<img width="553" height="351" alt="image" src="https://github.com/user-attachments/assets/443fb01b-a202-45c5-b71e-6d7e5961a297" />


Decoded Message:
Hi, The major on the Earth,

The abducted CoCanDians are with me, including the president's daughter. 
Don't worry, they are safe in a secret location.

Send me 1 billion Candies in cash with a spaceship, and my autonomous bots 
will safely bring back your citizens.

I heard that CoCanDians have the best brains in the universe. Solve the 
puzzle I sent as an attachment for the next step.

I'm approximately 12.8 light minutes away from the Sun.

My advice for the puzzle: Don't trust your eyes.

----
📎 Step 4 — Extract the Attachment
- Scroll down in the email to find the attachment section
- Look for `Content-Type: application/pdf`
- Note the filename: `puzzle_to_CoCanDa.pdf`

Step 5: Decode and Analyze File Signature
- In CyberChef, open a new tab
- Paste the base64 attachment data
- Add "From Base64" operation
- Add "To Hex" operation to view the file signature
Check the first bytes (magic number):
Look for: `50 4B 03 04`
Compare with Gary Kessler's File Signatures table
- `50 4B 03 04` = ZIP file signature
- Not a PDF! (PDF signature is `25 50 44 46`)

<img width="553" height="537" alt="image" src="https://github.com/user-attachments/assets/0a6d52c7-96df-465f-a452-17779e2757c4" />
<img width="553" height="292" alt="image" src="https://github.com/user-attachments/assets/6998c598-efc1-47a1-ba23-6b9ab0a7627a" />


Step 6: Save the Attachment
- Remove "To Hex" operation in CyberChef
- Click "Save output to file"
- Save as: `attachment.zip`
<img width="553" height="276" alt="image" src="https://github.com/user-attachments/assets/925b9c78-5972-4db6-8b22-396c5b21760e" />
-----

Step 7: Extract ZIP Contents
- Right-click `attachment.zip`
- Extract all files
- Navigate to the extracted folder: `puzzle_to_CoCanDa`
- Enable viewing hidden files:
- Windows: View → Show → Hidden items
- Check "File name extensions"
Files Found:
- `daughters_crown` (no extension)
- `good_job_major` (no extension)
- `money.xlsx` (hidden file)
<img width="553" height="730" alt="image" src="https://github.com/user-attachments/assets/e2619c12-4766-4a99-be0e-c67f5cd3135c" />
<img width="553" height="122" alt="image" src="https://github.com/user-attachments/assets/e516bad1-4252-46c2-9cc4-4617364d8ef9" />

---
👑 Step 8: Analyze "daughters_crown"
- Open HxD (hex editor)
- Drag daughters_crown into HxD
- Check first bytes: `FF D8 FF E0`
- Reference file signatures: This is a JPEG file
- Rename file to `daughters_crown.jpeg`
- Open the image
<img width="466" height="265" alt="image" src="https://github.com/user-attachments/assets/4711bc2d-5f7f-4278-bf16-9fb7b45eca06" />


Step 9: Analyze "good_job_major"
- Open new tab in HxD
- Drag `good_job_major` into HxD
- Check first bytes: `25 50 44 46`
- This is a PDF file
- Rename to `good_job_major.pdf`
- Open the PDF
<img width="553" height="243" alt="image" src="https://github.com/user-attachments/assets/0a324729-7397-4150-b92c-aa06bee848f9" />
<img width="553" height="330" alt="image" src="https://github.com/user-attachments/assets/bbe751e8-2649-45db-8309-b116770827bb" />


Step 10: Analyze "money.xlsx"
- Open new tab in HxD
- Drag `money.xlsx` into HxD
- Check first bytes: `50 4B 03 04`
- This matches ZIP/Microsoft Office Open XML format
- File is legitimate Excel format
- Open with Excel or upload to Square X File Viewer
Sheet 1 Content:
Whatever you have seen or read till now is fake.

Our intention was not for money. It is the beginning of the war with CoCanDa.

It's not that easy to find me, Major. I will also stay in the same location, 
but I bet CoCanDians can't do anything in my planet.

Find and come ASAP. I'm waiting.

----
Step 12: Examine Sheet 3
- Click on "Sheet3" tab
- Appears empty at first
- Select all cells (Ctrl+A)
- Right-click → Clear Formatting

Step 13: Decode Hidden Message
- Open new tab in CyberChef
- Paste base64 string
- Add "From Base64" operation
Decoded Content:
The Martian Colony,Beside Interplanetary Spaceport
<img width="553" height="460" alt="image" src="https://github.com/user-attachments/assets/cd4907c4-f90b-4b9f-a9a5-feca3a1b8134" />
<img width="553" height="342" alt="image" src="https://github.com/user-attachments/assets/cbdba428-aeff-400c-a8ce-e6eef0f90d00" />

----

## Answers
Question 1: Email Service Used
Answer: `emkei.cz.`
How to find:
- Located in email headers (X-headers or Received fields)
- MK's Fake Mailer service

Question 2: Reply-To Email Address
Answer: `negeja3921@pashter.com`
How to find:
- Located in email headers under "Reply-To:" field
- Note discrepancy with "From:" address

Question 3: Attachment Filetype
Answer: `.zip`
How to find:
File signature analysis showed 50 4B 03 04
Despite PDF extension, actual format was ZIP

Question 4: Malicious Actor's Name
Answer: `Pestero Negeja`
How to find:
ExifTool metadata analysis
Found in "Author" field of attachment files

Question 5: Attacker's Location
Answer: 
How to find: `The Martian Colony,Beside Interplanetary Spaceport`
Hidden in Sheet3 of money.xlsx
Base64 encoded with white text formatting
Revealed after clearing cell formatting

Question 6: C&C Domain
Answer: `pashter.com`
How to find:
Reply-To email address domain
Only external domain tied to attacker
Used for command and control communications

-----
## Key Takeaways
Red Flags Identified
- SPF Failure: Sender not authorized by domain
- Mismatched Domains: From vs Reply-To addresses
- Fake Email Service: Using mkacz.cz (fake mailer)
- File Extension Spoofing: PDF claimed but ZIP actual
- Hidden Content: White text on white background
- Multiple Encoding Layers: Base64 used throughout
---
## Attack Techniques Used
- Email Spoofing: Fake sender address
- File Type Obfuscation: Misleading extensions
- Steganography: Hidden content in Excel
- Social Engineering: Ransom demand with puzzle
- Data Encoding: Base64 to hide content
----
## Detection Methods
✅ Email header analysis

✅ File signature verification

✅ Metadata extraction

✅ Base64 decoding

✅ Hidden content revelation

✅ Cross-reference multiple sources















