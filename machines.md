|FQDN                                             | workerType         | Signing type(s)                           | Roots                      | Last Reimage | Last Puppet Run | Notes      |
|:------------------------------------------------|:-------------------|:------------------------------------------|:---------------------------|:-------------|:-------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | ???          | ??? | puppetized with py38 and poller post-2020-layoffs, quarantined for mozilla vpn signing (bhearsum/aki) |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | ???          | ??? | puppetized with py38 and poller post-2020-layoffs, quarantined for adhoc mac signing |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-18 | 2021-03-18 | Stuck post-reimage [bug 1706214](https://bugzilla.mozilla.org/show_bug.cgi?id=1706214) |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-18 | 2021-03-18 | dividehex duo 20210420 - reimage afterwards |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-18 | 2021-03-18 | |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-18 | 2021-03-18 | |
| mac-v3-signing14.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing15.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing16.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing17.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing18.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing19.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| mac-v3-signing20.srv.releng.mdc1.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-18 | 2021-03-18 | |
| tb-mac-v3-signing3.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker       | 2021-03-19 | 2021-03-19 | |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-03-18 | 2021-03-18 | |
| dep-mac-v3-signing3.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                                 | /builds/{dep1,dep2,tb-dep} | 2021-03-19 | 2021-03-19 | |
