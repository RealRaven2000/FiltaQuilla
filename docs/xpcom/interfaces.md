# FiltaQuilla privileged API inventory

Declared Thunderbird range in this checkout: `140.0` through `163.*`.

Follow the privileged API checking workflow in the global `xpcom.md`.

This starting index comes from explicit interface and service references
in tracked source outside the top-level documentation and test trees.
Verify the shipped load paths and resolve service aliases, dynamic
lookups, callback interfaces, and remaining member signatures before
using this as a complete compatibility inventory.

## nsIMsgHeaderParser

| Member and upstream signature | FiltaQuilla callers |
| --- | --- |
| `Array<msgIAddressObject> parseEncodedHeader(in ACString aEncodedHeader, [optional] in string aHeaderCharset, [optional] in boolean aPreserveGroups)` | [Add Sender](../../content/filtaquilla.js#L872) passes `aEncodedHeader: aHeader`, `aHeaderCharset: undefined`, `aPreserveGroups: false`. [Bcc search](../../content/filtaquilla.js#L1618) passes `aEncodedHeader: bccList`, `aHeaderCharset: undefined`, `aPreserveGroups: false`. |
| `readonly attribute AString name` and `readonly attribute AString email` on `msgIAddressObject` | Add Sender and Bcc search read both fields from the returned mailboxes. |
| `AString toString()` on `msgIAddressObject` | Add Sender formats mailboxes for its local helper's output. |

Thunderbird removed `parseHeadersWithArray()` in 71, before FiltaQuilla's
supported range. The Bcc matcher now uses the same parser as Add Sender.
The Node check exercised all eight Bcc operators with a stub header parser and
asserted the exact arguments. FiltaQuilla 6.3.4pre7 also installed and activated
in temporary profiles on the exact ESR and Release builds below. The Bcc
matcher passed all eight operators using the native parser, including a
MIME-encoded display name, email addresses, and empty Bcc. The smoke check
called the matcher directly, without running a filter against a mailbox.
[Removal bug](https://bugzilla.mozilla.org/show_bug.cgi?id=1585512) ·
[Upstream IDL](https://github.com/thunderbird/thunderbird-desktop/blob/main/mailnews/mime/public/nsIMsgHeaderParser.idl)

| Thunderbird | Build ID | Thunderbird source | Gecko source |
| --- | --- | --- | --- |
| 140.15.0 ESR | `20260828005046` | `07b07d600bccd509bdf75bad761310fd95cc928d` | `1ace7e56a446a26f61ef013ac6967e8186f47704` |
| 162.0 Release | `20261203224436` | `4f1c76d0853703f391527c838ebf861567971702` | `29183ffe834af8f8622376858e079aa4585c2c1f` |

The [163 beta spot check](versions/163.0b2.md) covers the same parser path.

## Explicit XPCOM interface references

| Interface | Source references |
| --- | --- |
| `nsIAbCard` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIAbDirectory` | [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js) |
| `nsIAbManager` | [content/filtaquilla.js](../../content/filtaquilla.js), [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js) |
| `nsICategoryManager` | [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsIContentPolicy` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIConverterInputStream` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `nsIExternalProtocolService` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `nsIFile` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/filtaquilla.js](../../content/filtaquilla.js), [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIFileOutputStream` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIFilePicker` | [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js) |
| `nsIFileURL` | [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIFolderListener` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIIOService` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `nsIJunkMailPlugin` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsILoadInfo` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIMessenger` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMimeConverter` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMIMEService` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIMsgDBHdr` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMsgFilterService` | [content/filtaquilla.js](../../content/filtaquilla.js), [content/scripts/filtaquilla-messenger.js](../../content/scripts/filtaquilla-messenger.js) |
| `nsIMsgFolder` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMsgImapMailFolder` | [content/filtaquilla.js](../../content/filtaquilla.js), [content/folderPropsOverlay.js](../../content/folderPropsOverlay.js) |
| `nsIMsgIncomingServer` | [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsIMsgMailSession` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMsgMessageUrl` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIMsgTagService` | [content/filtaquilla.js](../../content/filtaquilla.js), [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js) |
| `nsIMutableArray` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIObserverService` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIPrefBranch` | [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIPrefService` | [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsIProcess` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIScriptableInputStream` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `nsIScriptableUnicodeConverter` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `nsIScriptError` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `nsIStringBundleService` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js), [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsISubstitutingProtocolHandler` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js) |
| `nsISupportsCString` | [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsISupportsString` | [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs) |
| `nsITimer` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/filtaquilla.js](../../content/filtaquilla.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `nsIWindowMediator` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |

## Privileged service references to resolve

| Service reference | Source references |
| --- | --- |
| `MailServices.accounts` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `MailServices.copy` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `MailServices.headerParser` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `MailServices.messageServiceFromURI` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `MailServices.mimeConverter` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `MailServices.sys` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `Services.appinfo` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `Services.console` | [content/filtaquilla.js](../../content/filtaquilla.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.dirsvc` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.io` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.jsm` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js) |
| `Services.logins` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js) |
| `Services.obs` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/api/NotifyTools/implementation.js](../../content/api/NotifyTools/implementation.js), [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/scripts/notifyTools.js](../../content/scripts/notifyTools.js) |
| `Services.prefs` | [content/api/LegacyPrefs/implementation.js](../../content/api/LegacyPrefs/implementation.js), [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/filtaquilla.js](../../content/filtaquilla.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js), [content/inheritedPropertiesGrid.sys.mjs](../../content/inheritedPropertiesGrid.sys.mjs), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.scriptloader` | [content/api/DomContentScript/implementation.js](../../content/api/DomContentScript/implementation.js), [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/filtaquilla.js](../../content/filtaquilla.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js), [content/fq_FilterEditor.js](../../content/fq_FilterEditor.js), [content/scripts/filtaquilla-messenger.js](../../content/scripts/filtaquilla-messenger.js) |
| `Services.scriptSecurityManager` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.tm` | [content/filtaquilla.js](../../content/filtaquilla.js) |
| `Services.vc` | [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `Services.wm` | [content/api/DomContentScript/implementation.js](../../content/api/DomContentScript/implementation.js), [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js), [content/ToneQuillaPlay.sys.mjs](../../content/ToneQuillaPlay.sys.mjs) |
| `Services.ww` | [content/api/FiltaQuilla/implementation.js](../../content/api/FiltaQuilla/implementation.js), [content/filtaquilla-util.js](../../content/filtaquilla-util.js) |
| `Services.xulStore` | [content/api/WindowListener/implementation.js](../../content/api/WindowListener/implementation.js) |
