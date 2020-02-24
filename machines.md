|FQDN                                             | workerType         | Signing type(s)                   | Roots                | Notes      |
|:------------------------------------------------|:-------------------|:----------------------------------|:---------------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | updated with poller (escapewindow/notarization-poller branch) |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing5.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing6.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | updated with poller (escapewindow/notarization-poller branch) |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker | puppetized |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker | needs puppetizing |
| mac-v3-signing10.srv.releng.mdc2.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing11.srv.releng.mdc2.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing12.srv.releng.mdc2.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| mac-v3-signing13.srv.releng.mdc2.mozilla.com    | signing-mac-v1     | fx nightly, release, notarization | /builds/scriptworker |            |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker | updated with poller (escapewindow/notarization-poller branch) |
| tb-mac-v3-signing2.srv.releng.mdc2.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization | /builds/scriptworker | puppetized |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                         | /builds/dep1, /builds/dep2, /builds/tb-dep|  |
| dep-mac-v3-signing2.srv.releng.mdc2.mozilla.com | dep-signing-mac-v1 | fx/tb dep                         | /builds/dep1, /builds/dep2, /builds/tb-dep|  |
