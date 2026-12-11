Thanks again for the quick and precise fixes – with 6.3.4pre3 we are now cleaning
our Sent folder (≈ 49,000 messages, 31 GB on IMAP) year by year, and it works well.

A small suggestion for convenience: when "Detach attachments to" runs on a large
batch (manual run on a folder or on selected messages), there is currently no visible
sign that processing has finished – I check the console for
"copyListener.onStopCopy(0)".

Would it be possible to show a short notification or status bar message at the end
of the batch, ideally with a summary? For example:
"FiltaQuilla: 312 messages processed, 845 attachments detached, 0 errors".

This would make long runs much easier to follow without the developer console.

Many thanks for your work on FiltaQuilla!
PS I'm using the "activé" console here, which is OK, but it would be even better with an informational message from FiltaQuilla