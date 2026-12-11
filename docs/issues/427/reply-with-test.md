Thanks for reporting this. FiltaQuilla's Bcc filter was calling an address parser that Thunderbird had removed. The test build above uses the supported parser to match Bcc recipient names and email addresses.

Test version: [filtaquilla-6.3.4pre5.zip](https://github.com/user-attachments/files/36243408/filtaquilla-6.3.4pre5.zip)

Could you install the test build and rerun the same filter in Thunderbird 162? If possible, try it on two messages in your Sent folder with a visible Bcc field, one that should match and one that should be skipped. Please let me know whether both behave as expected and paste any new Error Console message if the filter still fails.

---

To install version above download zip file and drag the file into Thunderbird Add-ons Manager (do not extract contents, it won't install like that)
