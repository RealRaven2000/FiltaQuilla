Thanks for the detailed report and for tracing the overwrite to Thunderbird’s silent detach mode. Could you test this prerelease on Thunderbird 162?

[filtaquilla-6.3.5pre3.zip](https://github.com/user-attachments/files/37084618/filtaquilla-6.3.5pre3.zip)

*Detach Attachments To* now reserves a unique filename in the target folder before Thunderbird saves each attachment and updates the link in the message.

Could you repeat your two-message test with a third, different `Rechnung.pdf` already in the target folder? Please check that the original file is intact, that the folder contains three distinct PDFs, and that opening the attachment from each message brings up the correct PDF.

---

To install version above download zip file and drag the file into Thunderbird Add-ons Manager (do not extract contents, it won't install like that)
