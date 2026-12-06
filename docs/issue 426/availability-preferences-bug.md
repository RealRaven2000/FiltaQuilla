Title: Changing action and search-term preferences does not refresh runtime availability

While testing quickFilters assistant validation, enabling FiltaQuilla's Archive Message action did not make it available immediately. Pressing Check again or reopening the assistant still reported it unavailable. A Thunderbird restart has not yet been confirmed as resolving the test.

The Archive Message action's isValidForType() reads the cached archiveMessageEnabled flag. setOptions() loads that and other action and search-term availability preferences into cached flags. The legacy window observes filtaquilla-options-changed and calls setOptions(), but the options page saves checkbox values through LegacyPrefs.setPref() without sending that notification.

Investigate refreshing the legacy availability cache after settings writes, using the established settings-to-background NotifyTools bridge. Check every action and search-term availability flag backed by setOptions(). Availability checks should reflect saved preference changes immediately, in both enable and disable directions, without restarting Thunderbird or reopening the assistant.

Keep this scoped to configuration availability. Whether existing filters should execute disabled actions is a separate behavior decision; do not change execution semantics as part of this fix.
