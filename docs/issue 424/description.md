
Title: detachAttachments fails with TypeError on _rawHeaders.get(...) is undefined

FiltaQuilla 6.3.3 – Thunderbird 161.0 (64-bit, release) – Windows – IMAP (OVH Exchange)

Filter action "Detach attachments to" on Sent folder (manual run).
The first messages are detached correctly (onStopCopy(0)), then most messages fail with:

FiltaQuilla._detachAttachments() TypeError: can't access property "some",
attachmentPart.headers._rawHeaders.get(...) is undefined
  _detachAttachments chrome://filtaquilla/content/filtaquilla.js:1023
followed by copyListener.onStopCopy(2147500037) / NS_ERROR_FAILURE.

Affected messages seem to be mostly forwarded ("Fwd:") / older messages.
Native "Delete all attachments" works on the same messages.
Full console export attached.

[console-export-2026-12-3_19-32-9.txt](https://github.com/user-attachments/files/35829048/console-export-2026-12-3_19-32-9.txt)