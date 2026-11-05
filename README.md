# Family E1002 OTA

Current public application: **v1.4.1**, sequence **1004001**.

Anonymous signed applications only. No private household rules, names, action titles, credentials, flash backups or signing keys are published here. Existing Wi-Fi, token and rules survive OTA. Dual-2MB layout required; do not overwrite configuration with factory images.

v1.4.1 splits the lower area at approximately two-thirds width: activities and their child names stay left of the vertical divider, while current actions use the right column with separate heading, name and wrapped title. School/date/battery/footer coordinates remain unchanged. This is a layout-only update; the current private rule revision and content are unchanged. There are no additional daily wake-ups or refresh cycles.

Signed private rules are independently revisioned, size/schema/glyph validated and fetched using a separately provisioned repository-scoped read-only token. Failed checks retain old rules. Local manual edits pause cloud synchronization. Checks share the existing 00:05 wake window. Optional current-action data requires firmware v1.4.0 or later.

Build, ten synchronization tests and nineteen renderer scenarios passed, including column boundaries, text collision, long titles, two children and overflow. Upper/footer commands match the v1.4.0 archive. Distribution TLS, signature and complete image SHA256 verified. Home installation and visual confirmation remain pending. Earlier hardware testing verified OTA resume and TIMER wake; automatic firmware failure rollback, sleep current and endurance remain unverified.
