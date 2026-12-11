Thanks for flagging this. The fix in pre3 addressed the attachment selection problem with embedded images; this sounds like a separate intermittent issue during batch processing.

Because the messages are processed successfully when you run the filter again, we cannot yet tell whether the first pass skipped the custom action for those messages or whether the IMAP rewrite did not complete as expected. Several rewrites in a row could be related, but the observation alone does not confirm that.

If the log is available, comparing the first pass with its successful rerun may show whether the detach action reached the messages that were left untouched. If this happens again, an approximate batch size and number of affected messages would also help. Please redact message subjects or addresses from any additional log excerpts.

If this continues, please track it as a separate issue so we can investigate the batch behavior independently from the attachment selection fix. There is no need to reproduce it just for this report.
