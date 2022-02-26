|FQDN                                             | workerType         | Signing type(s)                           | Roots                      | Last Reimage | Notes      |
|:------------------------------------------------|:-------------------|:------------------------------------------|:---------------------------|:-------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | ???          | puppetized with py38 and poller post-2020-layoffs, quarantined for mozilla vpn signing (bhearsum/aki) |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-04 | 2022-02-25 :hneiva -> need reimage - puppet not working |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | 2022-02-25 :hneiva -> need reimage - puppet not working |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-06-14 | |
| mac-v3-signing14.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing15.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing16.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-06 | |
| mac-v3-signing17.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| mac-v3-signing18.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| mac-v3-signing19.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | 2022-02-25 :hneiva -> need reimage - puppet not working |
| mac-v3-signing20.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | 2022-01-18 :hneiva using it to work on VPN signing  |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| tb-mac-v3-signing3.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-05-17 | |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-05-17 | |
| dep-mac-v3-signing3.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-05-17 | |
