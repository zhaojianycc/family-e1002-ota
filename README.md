# Family E1002 OTA

Current public application: **v1.4.0**, sequence **1004000**.

Anonymous signed applications only. No private household names, school schedules, action titles, credentials, flash backups or signing private keys are published here. Existing device Wi-Fi, private-rule token and rules survive OTA. Dual-2MB layout required; never overwrite user configuration with factory images.

v1.4.0 adds an optional compact current-action strip in existing space above the footer, retaining school, three activity-row, battery, date and footer coordinates. Optional private rules may specify up to one current action per child. No configured actions retains the old layout. History stays in private project documents. No extra daily wake-ups.

Private-rule synchronization remains opt-in using a repository-scoped read-only token configured through local management. Signed rule packets declare their minimum firmware version; older firmware keeps prior compatible rules. Signed downloads are revisioned, size-limited and schema/glyph validated; failures retain old content. Local manual edits pause automatic synchronization. Daily checks use the 00:05 wake window.

Build, compatibility/layout-preservation checks, ten synchronization tests and eighteen renderer previews passed. Public image download/TLS/signature/SHA256 verified; new-strip text has no overlap or truncation in tested scenes. Device installation and visual confirmation of this version remain pending. Earlier v1.2.4 hardware testing verified OTA resume and TIMER wake. Automatic firmware failure rollback, sleep current and endurance remain unverified.
