Important for Release channel users (**154 and later**): With Thunderbird's new 2-week release cycle, there is an elevated risk of unexpected breakages. While I regularly test FiltaQuilla against daily builds, timely fixes depend on **early reporting** from Release users. Please follow the <a href='https://github.com/RealRaven2000/FiltaQuilla/issues'>issue tracker</a> and report any regressions promptly to help maintain compatibility.

**Changes in 6.3.4**

- Added support for Thunderbird 163.*.
- Fixed “Detach Attachments To” stopping when an attachment has no `Content-Disposition` header. Inline images stay in the message while separate attachments are detached. #424
- Changes to which filter actions and conditions are enabled now take effect without restarting Thunderbird. #426
- Fixed an error that prevented Bcc filter conditions from matching recipient names and email addresses. #427

**Changes in 6.3.3**

- Bumped up compatibility with Thunderbird 162.*.

**Changes in 6.3.2**

- Made FiltaQuilla compatible with Thunderbird 160.*.
- Fixed save completion errors on Thunderbird 159 beta caused by the removal of `msgHdrFromURI`, which could also delay subsequent move actions. #421
- Fixed JavaScript editor failing to open when the calculated popup height was not an integer. #419

**Recent History: 6.3.1**

- Made FiltaQuilla compatible with Thunderbird 159.*.
- Improved startup reliability by allowing more time for Thunderbird windows to finish loading.
- Fixed errors in the Save Message as File filter action caused by a changed Thunderbird API. #417

**TO DO NEXT**

- Restore the “Folder Name” search term on newer Thunderbird versions #377.
- Support custom filenames when saving or detaching attachments #219.
- Review `attachRegEx_match` for current Thunderbird versions.

**Support My Work**

As I am often asked about added features for filter conditions and actions for my add-on [quickFilters](https://addons.thunderbird.net/addon/quickfilters/), FiltaQuilla is a better location for extending filter behavior—specifically by adding new types of actions and conditions. If you want to **support the FiltaQuilla project**, please install quickFilters and **purchase a [quickFilters Pro](https://quickfilters.quickfolders.org/premium.html) license.** You can also [donate directly here](https://quickfilters.quickfolders.org/filtaquilla.html#donate).
