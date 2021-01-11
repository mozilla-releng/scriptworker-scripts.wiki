|FQDN                                             | workerType         | Signing type(s)                   | Roots                | Notes      |
|:------------------------------------------------|:-------------------|:----------------------------------|:---------------------|:-----------|
| mac-v3-signing1.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs, quarantined for mozilla vpn signing (bhearsum/aki) |
| mac-v3-signing2.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs, quarantined for adhoc mac signing |
| mac-v3-signing3.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing5.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing6.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing7.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing8.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing9.srv.releng.mdc1.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing10.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing11.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing12.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | puppetized with py38 and poller post-2020-layoffs |
| mac-v3-signing13.srv.releng.mdc2.mozilla.com     | signing-mac-v1     | fx nightly, release, notarization, poller | /builds/scriptworker | bhearsum using it to work on https://jira.mozilla.com/browse/RELENG-225 |
| tb-mac-v3-signing1.srv.releng.mdc1.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker |    |
| tb-mac-v3-signing2.srv.releng.mdc2.mozilla.com  | tb-signing-mac-v1  | tb nightly, release, notarization, poller | /builds/scriptworker | quarantined: reimaging issues |
| dep-mac-v3-signing1.srv.releng.mdc1.mozilla.com | dep-signing-mac-v1 | fx/tb dep                         | /builds/dep1, /builds/dep2, /builds/tb-dep|  |
| dep-mac-v3-signing2.srv.releng.mdc2.mozilla.com | dep-signing-mac-v1 | fx/tb dep                         | /builds/dep1, /builds/dep2, /builds/tb-dep|  |
