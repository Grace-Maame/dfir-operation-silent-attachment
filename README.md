# dfir-operation-silent-attachment
Digital forensics investigation unpacking a disguised PDF email attachment through magic-byte header repair, PNG custom chunk (hiVe) steganography, Base32 decoding, and corrupted ZIP archive recovery.
Operation Silent Attachment: Multi-Stage DFIR Investigation

Would you recognize a confidential archive hiding inside an ordinary-looking PDF report? In digital forensics, what you see on the surface is rarely the whole story.
In my latest digital forensics investigation, I set out to uncover the truth behind a suspicious email carrying what looked like a routine corporate PDF report. Instead of trusting what appeared on the surface, I examined the raw data underneath—and discovered a clever, four-stage digital puzzle:

1. Securing the Scene & Checking the Trail

Before touching anything, I inspected the raw email headers to confirm who sent the message, safely extracted the attachment, and generated its unique digital fingerprint (SHA-256 hash). All repairs were carried out strictly on working copies so the original evidence remained completely untouched.

2. Unmasking a File in Disguise

Even though the attachment was named like a PDF and carried a fake PDF opening code, looking deeper into its structure proved it was actually a PNG image wearing a disguise. By manually restoring the image's true opening signature byte by byte, the real picture came back to life.

3. Finding a Secret Pocket Inside the Image

Going beyond what the eye can see on screen, I inspected the internal building blocks of the PNG image and discovered a custom hidden section (hiVe) quietly smuggling a block of scrambled text (Base32) inside the file.

4. Fixing a Broken Lock to Recover the Evidence

Unscrambling that hidden text revealed a compressed ZIP folder—but its opening code had been deliberately overwritten with fake bytes so no one could open it. Repairing that damaged opening code unlocked the folder and exposed the confidential review document hidden inside.

Key Takeaway & Acknowledgments

This investigation reinforced a core rule of digital forensics: surface labels and file extensions can easily deceive, but raw data never lies when you know where to look.
A sincere thank you to my boss, Daniel Anyemedu of HIVE Consult, for designing such a practical, thought-provoking challenge that sharpens our analytical thinking and builds real-world investigative skills!

Full Investigation Report
[Read the Full Forensic Investigation Report (PDF)](dfir-operation-silent-attachment.pdf)
#HIVEConsult #DigitalForensics #CyberSecurity #IncidentResponse #DataRecovery #ContinuousLearning
