Here is a test build for this issue:

[filtaquilla-6.3.4pre4.zip](https://github.com/user-attachments/files/35944564/filtaquilla-6.3.4pre4.zip)

The options page saves settings through LegacyPrefs. Previously, the legacy window refreshed its cached action and search-term availability flags only after receiving the `filtaquilla-options-changed` observer notification, but saving a setting in the options page did not send that notification.

This build sends a refresh request after saving a preference that controls action or search-term availability. The background handles that request through NotifyTools, and the legacy window forwards it to the existing options-changed observer. `setOptions()` then reloads the saved preferences into the cached flags. Attachment Regex is also registered with Thunderbird when enabled during the session.

Please check that enabling and then disabling **Archive Message** updates its availability during the same Thunderbird session, without restarting Thunderbird or reopening the quickFilters assistant. If convenient, please also check an enabled search term, including **Attachment Regex** when it was disabled at startup. Existing filter execution behavior is unchanged by this fix.

---

To install version above download zip file and drag the file into Thunderbird Add-ons Manager (do not extract contents, it won't install like that)
