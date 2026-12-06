Thanks a lot for the quick fix! Tested 6.3.4pre1 (Thunderbird 161.0, Windows, IMAP – OVH Exchange)
on the Sent folder.
Good news:
- The TypeError is gone; attachments are now detached correctly on the messages that failed before.
(In IMAP, the message view only refreshed after restarting Thunderbird / switching folders.)
- Real attachments with the same file name are overwritten in the target folder (no duplicates),
which is perfect for us.
Remaining issue: inline/embedded images are detached too.
- Outlook-style embedded images (image001.jpg / image003.jpg, partNum 1.1.2 inside
multipart/related, no content-disposition header) are treated as attachments
(isAttachment: true) and removed, so the images in the message body are broken.
- Unlike real attachments, these images are saved as duplicates each time,
which suggests they go through a different code path.
- Suggestion: a part without content-disposition but inside multipart/related
(or with a Content-ID) should be considered inline and skipped.
Console logs attached. Happy to test another build.