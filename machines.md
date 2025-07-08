## Current M2 Mac Signers

Uses macos-signer-latest branch in ronin_puppet: 
https://github.com/mozilla-platform-ops/ronin_puppet/tree/macos-signer-latest#

|FQDN                                                     | Last Reimage | Notes      |
|:--------------------------------------------------------|:-------------|:-----------|
| dep-mac-v4-signing01.srv.releng.mdc1.mozilla.com        | 2025-04-26   | |
| dep-mac-v4-signing02.srv.releng.mdc1.mozilla.com        | 2025-04-26   | |
| fx-mac-v4-signing01.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| fx-mac-v4-signing02.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| fx-mac-v4-signing03.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| fx-mac-v4-signing04.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| tb-mac-v4-signing01.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| tb-mac-v4-signing02.srv.releng.mdc1.mozilla.com         | 2025-04-26   | |
| vpn-mac-v4-signing01.srv.releng.mdc1.mozilla.com        | 2025-04-26   | |
| adhoc-mac-v4-signing01.srv.releng.mdc1.mozilla.com      | 2025-04-26   | |

_________________

## Old mac signers (still working)

|FQDN                                             | workerType         | Signing type(s)                           | Roots                      | Last Reimage | Notes      |
|:------------------------------------------------|:-------------------|:------------------------------------------|:---------------------------|:-------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-04-21 | |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-03-03 | |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-04-11 | |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-03-03 | |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-06-14 | |
| mac-v3-signing14.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing15.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing16.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing17.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-06-10 | :hneiva using for dev and testing |
| mac-v3-signing19.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-07-27 | |
| mac-v3-signing20.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | adhoc signing, notarization               | /builds/scriptworker       | 2021-05-17 | 2022-01-18 Adhoc signing - DO NOT RUN PUPPET |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2022-04-11 | |
| ~~tb-mac-v3-signing3.srv.releng.mdc1.mozilla.com~~ DEAD | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | https://mozilla-hub.atlassian.net/browse/RELOPS-1243 |
| vpn-mac-v3-signing1.srv.releng.mdc1.mozilla.com | vpn-signing-mac-v1 | vpn release                               | /builds/scriptworker       | 2021-05-17 | |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb/vpn dep                             | /builds/{dep1,dep2,tb-dep} | 2021-05-17 | |
| dep-mac-v3-signing3.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb/vpn dep                             | /builds/{dep1,dep2,tb-dep} | 2021-05-17 | |