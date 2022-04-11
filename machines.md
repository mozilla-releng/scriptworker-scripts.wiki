|FQDN                                             | workerType         | Signing type(s)                           | Roots                      | Last Reimage | Notes      |
|:------------------------------------------------|:-------------------|:------------------------------------------|:---------------------------|:-------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | ???          | puppetized with py38 and poller post-2020-layoffs, quarantined for mozilla vpn signing (bhearsum/aki) |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-03-03   | |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | 2022-04-06 :hneiva Investigating what's wrong with puppet. Will re-image after |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2022-03-03   | |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-06-14   | |
| mac-v3-signing14.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06   | |
| mac-v3-signing15.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06   | |
| mac-v3-signing16.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06   | |
| mac-v3-signing17.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | |
| mac-v3-signing18.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | 2022-03-28 :hneiva test reissuing mac cert |
| mac-v3-signing19.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | vpn                                       | /builds/scriptworker       | 2022-03-03   | 2022-02-25 :hneiva using for VPN Mac signing |
| mac-v3-signing20.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | MozillaVPN adhoc signing                  | /builds/scriptworker       | 2021-05-17   | 2022-01-18 :hneiva MozillaVPN adhoc signing  |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | 2022-04-06 :hneiva Investigating what's wrong with puppet. Will re-image after |
| tb-mac-v3-signing3.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17   | |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-05-17   | |
| dep-mac-v3-signing3.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-05-17   | |
