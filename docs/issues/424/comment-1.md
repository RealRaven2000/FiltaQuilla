Fixed in the attached test version: “Detach attachments to” could fail when an attachment had no `content-disposition` header. This header is optional, but FiltaQuilla assumed it was always present, causing the TypeError and stopping processing.
Please try this version on the affected messages and let me know whether detachment now completes successfully.

[filtaquilla-6.3.4pre1.zip](https://github.com/user-attachments/files/35914963/filtaquilla-6.3.4pre1.zip)

---

To install version above download zip file and drag the file into Thunderbird Add-ons Manager (do not extract contents, it won't install like that)