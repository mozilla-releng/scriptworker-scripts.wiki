# Notarization rollout

2020.07.15: the ronin-puppet changes have landed. Please refer to https://github.com/mozilla-releng/scriptworker-scripts/wiki/Manual-Rollout-with-Puppet .

The below are legacy instructions.

Some of the secrets are in the releng passwords repo, `notarization-*`.

## dep

n/a, the poller user is only needed for notarization.

## prod / tb-prod

* add `mac_notarize_part_1` and `mac_notarize_part_3` to `/builds/scriptworker/script_config.yaml`
* install notarization-poller
    * update `/builds/scriptworker/scriptworker-scripts` to `escapewindow/notarization-poller` (you may need to add the escapewindow remote and fetch)
    * `/builds/scriptworker/bin/python setup.py develop` in `/builds/scriptworker/scriptworker-scripts/notarization-poller`
    * might want to upgrade scriptworker and redo `python setup.py develop` in `scriptworker_client` and `iscript` as well
* create poller user via [add a user](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout-poller#add-a-user)
    * e.g. as root, `/usr/sbin/sysadminctl -addUser poller -password -`
    * paste in the pw from `notarization-prod`
* create `/builds/scriptworker/poller`, owned by `poller`
    * copy in `poller.yml`
        * copy from `mac-v3-signing2:/builds/scriptworker/poller/` for fx prod
        * copy from `tb-mac-v3-signing1:/builds/scriptworker/poller/` for tb prod
        * clientId is `poller-$HOSTNAME`
* [start in screen](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout-poller#start-up-screen)
* clean up: any files in `/tmp` etc

## TODO

* puppet!

# Steps

## add a user
* create the user: as root,

    * `/usr/sbin/sysadminctl -addUser $USER -admin -password -`

    * paste in the new user's password (these are listed in the passwords files)

## start up (screen)

In screen,

```
USER=poller
ROOT=/builds/scriptworker/poller

sudo su - $USER
cd $ROOT
../bin/notarization_poller poller.yaml
# This should start up and begin claimWork calls
ctrl-A D # to exit screen
```
