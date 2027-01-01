**Versions:** FiltaQuilla 6.3.4, Thunderbird 162.0 (Linux), IMAP account

### Problem

The filter action "Detach Attachments To" overwrites a file in the target folder if a file with the same name already exists there. There is no warning and no option to prevent it. The attachment that was saved first is lost, and the message it came from now links to a file with different content.

Generic names such as `Rechnung.pdf`, `Anhang.pdf`, `tmp.pdf` or `image001.jpg` occur in many messages, so running the filter over a larger folder loses attachments.

### Steps to reproduce

1. Have two messages in one folder, each with an attachment named `Rechnung.pdf`, but with different content.
2. Create a filter with the action "Detach Attachments To" and a target folder.
3. Run the filter manually on the folder.

### Result

- The target folder contains only one `Rechnung.pdf` (the content from one of the two messages).
- Both messages have their attachment removed and both link to this one file.
- The other attachment is gone.

In my test run on a folder with 29 attachments, 6 were lost this way.

### Expected

An existing file must not be overwritten. A unique name (as "Save Attachments To" already does) would solve it.

### Cause, as far as I can see from the source

- `content/filtaquilla.js`, `_detachAttachments()`: from Thunderbird 142 on it calls `AttachmentInfo.detachAttachments(msgHdr, attachmentInfos, directory.path)` without checking whether a file with that name already exists in the target folder.
- Thunderbird, `modules/AttachmentInfo.sys.mjs`, `detachAttachments()`: with a directory given it runs in silent mode. `#uniqueFilenames()` only makes names unique within the one message, then `saveToFile(path)` writes straight to the target and replaces an existing file. The interactive branch asks before replacing ("attachment-file-exists"), the silent branch does not.
- "Save Attachments To" does not have the problem because `saveFile()` in `content/api/FiltaQuilla/implementation.js` uses `IOUtils.createUniqueFile()`.

### Possible fix

In `_detachAttachments()`, the name of each `AttachmentInfo` is already set by FiltaQuilla (`name: _sanitizeName(attachmentPart.name, true)`). Checking the target folder there and choosing a unique name before calling `AttachmentInfo.detachAttachments()` would avoid the overwrite.