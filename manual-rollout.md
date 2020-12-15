# Notarization rollout

This is a list of manual steps to set scriptworkers up.

2020.07.15: tb and fx prod should all be puppetized, except for initial secrets population, initial startup, and maintenance. Dep still requires these steps.

Some of the secrets are in the releng passwords repo, `notarization-*`.

## dep

* [add self-signed developerID CA](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#self-signed-developerid-ca)
* [fix python 3 ssl](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#fix-python-3-ssl)
* [accept the xcode license](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#accept-xcode-license)
* create the `depbld1` and `depbld2` users via [add a user](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-a-user)
* create the `tbbld` user via [add a user](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-a-user)
* add the `depbld1`, `depbld2`, and `tbbld` users [to sudoers](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-to-sudoers)
* copy widevine repo up:

    * clone the widevine repo locally (private repo)
    * scp it up to host:/tmp

* create `/builds/dep1`, owned by `depbld1`
    * [create virtualenv](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#create-virtualenv)
    * copy in `widevine_dep.crt` and `dep-signing.keychain`
    * `scriptworker.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * `worker_id` will be `hostname` with `a`, `b`, or `tb` appended, e.g. `dep-mac-v3-signing1a`
        * `worker_group` will be `mdc1` or `mdc2`
        * make sure all `/builds` abspaths start with `/builds/dep1`
    * `script_config.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * make sure all `/builds` abspaths start with `/builds/dep1`
        * `dmg_prefix` should be "dep1"
* create `/builds/dep2`, owned by `depbld2`
    * [create virtualenv](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#create-virtualenv)
    * copy in `widevine_dep.crt` and `dep-signing.keychain`
    * `scriptworker.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * `worker_id` will be `hostname` with `a`, `b`, or `tb` appended, e.g. `dep-mac-v3-signing1a`
        * `worker_group` will be `mdc1` or `mdc2`
        * make sure all `/builds` abspaths start with `/builds/dep2`
    * `script_config.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * make sure all `/builds` abspaths start with `/builds/dep2`
        * `dmg_prefix` should be "dep2"
* create `/builds/tb-dep`, owned by `tbbld`
    * [create virtualenv](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#create-virtualenv)
    * copy in `widevine_dep.crt` and `dep-signing.keychain`

    * `scriptworker.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * `worker_type` will be `tb-depsigning-mac-v1`
        * `worker_id` will be `hostname` with `a`, `b`, or `tb` appended, e.g. `dep-mac-v3-signing1a`
        * `worker_group` will be `mdc1` or `mdc2`
        * make sure all `/builds` abspaths start with `/builds/tb-dep`
        * change `cot_product` to thunderbird
        * credentials will be different (tb-dep)
    * `script_config.yaml`
        * copy from `dep-mac-v3-signing1:/builds/dep1/`
        * make sure all `/builds` abspaths start with `/builds/tb-dep`
        * `dmg_prefix` should be "tb"
    * make sure everything is still owned by the right user
* [start in screen](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#start-up-screen)
* clean up: any files in `/tmp` etc

## prod
* [fix python 3 ssl](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#fix-python-3-ssl)
* [accept the xcode license](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#accept-xcode-license)
* create notary{1..10} via [add a user](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-a-user)
    * e.g. as root, `for i in {1..10}; do /usr/sbin/sysadminctl -addUser notary$i -password - ; done`
    * paste in the pw from `notarization-prod`
* add the `cltbld` user [to sudoers](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-to-sudoers)
* create `/builds/scriptworker`, owned by `cltbld`
    * [create virtualenv](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#create-virtualenv)
    * copy in `widevine_prod.crt`, `nightly-signing.keychain`, `release-signing.keychain`
    * `scriptworker.yaml`
        * copy from `mac-v3-signing5:/builds/scriptworker/`
        * `worker_id` will be `hostname`
        * `worker_group` will be `mdc1` or `mdc2`
    * `script_config.yaml`
        * copy from `mac-v3-signing5:/builds/scriptworker/`
* copy in `/home/cltbld/ed25519_privkey`
    * this is a text file with no EOL. If you create it by editing it, make sure to `perl -pi -e 'chomp if eof' ed25519_privkey`
    * make sure to `chown cltbld` and `chmod 400`
* [start in screen](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#start-up-screen)
* clean up: any files in `/tmp` etc

## tb prod

* [fix python 3 ssl](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#fix-python-3-ssl)
* [accept the xcode license](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#accept-xcode-license)
* create notary{1..10} via [add a user](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-a-user)
    * e.g. as root, `for i in {1..10}; do /usr/sbin/sysadminctl -addUser notary$i -password - ; done`
    * paste in the pw from `notarization-prod`
* add the `cltbld` user [to sudoers](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#add-to-sudoers)
* create `/builds/scriptworker`, owned by `cltbld`
    * [create virtualenv](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#create-virtualenv)
    * copy in `widevine_prod.crt`, `nightly-signing.keychain`, `release-signing.keychain`
    * `scriptworker.yaml`
        * copy from `tb-mac-v3-signing1:/builds/scriptworker/`
        * `worker_id` will be `hostname`
        * `worker_group` will be `mdc1` or `mdc2`
    * `script_config.yaml`
        * copy from `tb-mac-v3-signing1:/builds/scriptworker/`
* copy in `/home/cltbld/ed25519_privkey`
    * this is a text file with no EOL. If you create it by editing it, make sure to `perl -pi -e 'chomp if eof' ed25519_privkey`
    * make sure to `chown cltbld` and `chmod 400`
* [start in screen](https://github.com/mozilla-releng/scriptworker-scripts/wiki/manual-rollout#start-up-screen)
* clean up: any files in `/tmp` etc

## TODO

* puppet!
    * supervisor or launchdaemons
* log-aggregator
* mig
    * add to login alerts
* papertrail
    * make sure this shows up
* nagios
* fde
* shortlist

# Steps

## fix python 3 ssl

`sudo /Applications/Python\ 3.8/Install\ Certificates.command`

This will [fix the `SSL: CERIFICATE_VERIFY_FAILED` errors](https://stackoverflow.com/questions/40684543/how-to-make-python-use-ca-certificates-from-mac-os-truststore#comment89070798_42107877)

## self-signed developerID CA

(These are manual steps of these [build-puppet steps](https://github.com/mozilla-releng/build-puppet/blob/master/modules/signingserver/manifests/base.pp#L51-L65).)

```
# get certificate
curl -L https://github.com/mozilla-releng/build-puppet/blob/master/modules/signingserver/files/DeveloperIDCA.cer?raw=true -o /tmp/DeveloperIDCA.cer

# install certificate
sudo /usr/bin/security add-trusted-cert -r trustAsRoot -k /Library/Keychains/System.keychain /tmp/DeveloperIDCA.cer
# expected output: `SecTrustSettingsSetTrustSettings: The authorization was denied since no user interaction was possible.`

# verify:
sudo /usr/bin/security dump-keychain /Library/Keychains/System.keychain | /usr/bin/grep 'Developer ID Certification'
# should show some output
```
## accept xcode license
So we can use the xcode utilities
`sudo xcodebuild -license accept`

## add a user
* create the user: as root,

    * `/usr/sbin/sysadminctl -addUser $USER -admin -password -`

    * paste in the new user's password (these are listed in the passwords files)

## add to sudoers

    * as root, `visudo`, then add `$USER ALL=(ALL) NOPASSWD: ALL` per `depbld`/`tbbld`/`cltbld` user we're going to use to run `iscript`.

    * we currently only need `/usr/bin/su` for notarization (prod only) and `/usr/bin/pkgbuild` for both prod and dep, so we could restrict this further, e.g.

        ```
        # on prod boxen
        cltbld ALL=(root) NOPASSWD: ALL
        # on dep boxen
        depbld1 ALL=(root) NOPASSWD: /usr/bin/pkgbuild
        depbld2 ALL=(root) NOPASSWD: /usr/bin/pkgbuild
        tbbld ALL=(root) NOPASSWD: /usr/bin/pkgbuild
        ```

## create virtualenv
    
    # These will be different per machine
    VENV_ROOT=/builds/dep1
    VENV_USER=depbld1

    sudo mkdir -p $VENV_ROOT
    sudo python3 -mvenv --copies $VENV_ROOT
    sudo chown -R $VENV_USER $VENV_ROOT
    sudo su - $VENV_USER

    # Re-set VENV_ROOT, since we've su'ed
    VENV_ROOT=/builds/dep1

    cd $VENV_ROOT
    . bin/activate

    pip install scriptworker ptyprocess requests

    # install iscript
    git clone https://github.com/mozilla-releng/scriptworker-scripts
    cd scriptworker-scripts

    # mozbuild
    cd vendored/mozbuild
    python setup.py install
    cd ../..

    cd scriptworker_client
    python setup.py develop  # until this stabilizes a bit
    cd ..

    # iscript
    cd iscript
    python setup.py develop  # until this stabilizes a bit
    cd ..

    cd $VENV_ROOT

    # widevine
    # assumes we've already scp'ed the repo up to /tmp
    cp -r /tmp/widevine .
    cd widevine
    python setup.py develop
    cd ..

## create configs and startup script
You'll need:
* scriptworker.yaml
* script_config.yaml
* scriptworker_wrapper.sh:
```
#!/bin/bash

set +e

source /builds/scriptworker/virtualenv/bin/activate
/builds/scriptworker/virtualenv/bin/scriptworker /builds/scriptworker/scriptworker.yaml
```
## start up (screen)

In screen,

```
# these will be different per host/root
USER=depbld1
ROOT=/builds/dep1

sudo su - $USER
cd $ROOT
bin/scriptworker scriptworker.yaml
# This should start up and begin claimWork calls
ctrl-A D # to exit screen
```
