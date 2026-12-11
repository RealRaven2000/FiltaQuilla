Thanks for the detailed feedback and for testing on previously untouched messages! It is good to hear that the PDFs detach correctly to your network folder, the embedded images remain visible, and processing your larger Sent folder is going well. This confirms the fix for #424.

As a workaround for visible feedback, you can enable FiltaQuilla's **Show Desktop Notification** action in its settings and add it after **Detach Attachments To** in the same filter. This provides a notification when processing reaches that action, although it does not provide a summary of detached attachments or errors, or necessarily represent completion of the entire folder run.

A dedicated completion notification with a summary would be a useful enhancement, especially for manually started filter runs. Desktop notifications can be missed, so the separate issue would also be a good place to discuss whether you need a persistent completion message or another form of feedback. Please open a new issue for that request so we can discuss its requirements and track it independently. We would need to check how Thunderbird reports completion of the full filter run to ensure the notification and counts accurately describe the work completed.

Please also report the installation/replacement behavior and the target-folder path problem in separate issues, including the Thunderbird version and steps to reproduce each problem. We do not yet know whether the accented character caused the path error.

Let's keep this issue focused on the attachment detachment fix. Thanks again for your help confirming it!
