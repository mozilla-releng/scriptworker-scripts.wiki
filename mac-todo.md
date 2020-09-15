# mac todo

- finish puppetizing all prod boxes
  - just tb left
- fix [dep puppet](https://bugzilla.mozilla.org/show_bug.cgi?id=1648845)
  - puppetize dep boxes
- at some point, move 4 cert secrets into vault service, and use it from puppet
  - requires sec approval
  - this could mean we can reimage and have a running machine without any manual setup
- maintenance doc
  - how to update python modules and restart scriptworker
- run puppet periodically, with pinned deps
  - this will remove the need to ssh in to update scriptworker or iscript
