Overview
========

It is possible to upload Hunter binary cache to the server. This job can be done using Python script `maintenance/upload-cache-to-github.py` (which may be called by `jenkins.py --upload`). Note that downloading from server done by `file(DOWNLOAD ...)` CMake commands, so client is still CMake-only based.

For now only GitHub hosting supported. All big raw `*.tar.bz2` archives uploaded as assets to release with name `cache` (directory layout doesn't matter) and all small text files with meta information uploaded directly to branch `master` (directory layout matters) (see [hunter-cache](https://github.com/ingenue/hunter-cache) as example).

Extra servers can be added by modifying variable [HUNTER_CACHE_SERVERS](https://github.com/ruslo/hunter/wiki/usr.variables#hunter_cache_servers) before `HunterGate` command:

```cmake
list(APPEND HUNTER_CACHE_SERVERS "https://github.com/ingenue/hunter-cache")
HunterGate(URL ... SHA1 ...)
```

If you want to check that there is no 3rd party builds triggered by cmake and all packages downloaded from server you can use [HUNTER_DISABLE_BUILDS](https://github.com/ruslo/hunter/wiki/usr.variables#hunter_disable_builds) variable. Also variable [HUNTER_USE_CACHE_SERVERS](https://github.com/ruslo/hunter/wiki/usr.variables#hunter_use_cache_servers) can be used to specify downloading policy.

Logs
====

If `HUNTER_STATUS_DEBUG` is `ON` you can find some messages about external cache.

List of servers used ([HUNTER_CACHE_SERVERS](https://github.com/ruslo/hunter/wiki/usr.variables#hunter_cache_servers)):
```
-- [hunter *** DEBUG *** ...] List of cache servers:
-- [hunter *** DEBUG *** ...]   * https://github.com/ingenue/hunter-cache
```

Meta information not found on server (cache miss):
```
-- [hunter *** DEBUG *** ...] Try to download file (try #0 of 3):
-- [hunter *** DEBUG *** ...]   https://raw.githubusercontent.com/ingenue/hunter-cache/master/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/basic-deps.info
-- [hunter *** DEBUG *** ...]   -> /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/meta/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/basic-deps.info
-- [hunter *** DEBUG *** ...] File not found
-- [hunter *** DEBUG *** ...] Cache miss (no basic dependencies info found: /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/meta/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/basic-deps.DONE)
```

Meta information found on server (cache hit):
```
-- [hunter *** DEBUG *** ...] Try to download file (try #0 of 3):
-- [hunter *** DEBUG *** ...]   https://raw.githubusercontent.com/ingenue/hunter-cache/master/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/da39a3e/cache.sha1
-- [hunter *** DEBUG *** ...]   -> /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/meta/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/da39a3e/cache.sha1
-- [hunter] Cache HIT: GTest
-- [hunter] Cache info: /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/meta/2695528/GTest/1.8.0-hunter-p2/93148cb/da39a3e/a49b0e5/356a192/da39a3e/cache.sha1
```

Downloading archive with binaries:
```
-- [hunter *** DEBUG *** ...] Try to download file (try #0 of 3):
-- [hunter *** DEBUG *** ...]   https://github.com/ingenue/hunter-cache/releases/download/cache/da62fc35901e07d30db7a1c19b7358855978e11f.tar.bz2
-- [hunter *** DEBUG *** ...]   -> /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/raw/da62fc35901e07d30db7a1c19b7358855978e11f.tar.bz2
-- [hunter *** DEBUG *** ...] Unpacking:
-- [hunter *** DEBUG *** ...]   /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/Cache/raw/da62fc35901e07d30db7a1c19b7358855978e11f.tar.bz2
-- [hunter *** DEBUG *** ...]   -> /home/travis/build/ingenue/hunter/_testing/Hunter/_Base/3f0dbc9/6104b67/2695528/Install
```

* [Example of log](https://travis-ci.org/forexample/hunter-simple/jobs/116296645)

CI -> GitHub
============

Uploading from CI servers like Travis or AppVeyor require to store password as an environment variable `GITHUB_USER_PASSWORD` (note that you can create separate "bot" account to manage all this stuff).

Travis CI
---------

Excerpts from documentation ([1](https://docs.travis-ci.com/user/encryption-keys/) and [2](https://docs.travis-ci.com/user/environment-variables/#Encrypted-Variables)) for OSX  (see also [this repo](https://github.com/forexample/github-binary-release)):

```bash
> git clone https://github.com/ingenue/hunter # your repository here
    # note that this is repository where password **will be used** in .travis.yml
    # this repository is a fork of https://github.com/ruslo/hunter
> cd hunter
> gem install travis
> travis encrypt GITHUB_USER_PASSWORD=very-secured-password
...
Please add the following to your .travis file:

secure: "..."
```

If you have problems with installing `travis` try to install [ruby from brew](http://stackoverflow.com/questions/31972968/cant-install-gems-on-os-x-el-capitan):
```bash
> brew install ruby
```

Now you can add secure variable to `.travis.yml` matrix:
```
env:
  global:
    - secure: "uTvW...TAE="
  matrix:
    - PROJECT_DIR=... TOOLCHAIN=...
    - PROJECT_DIR=... TOOLCHAIN=...
```

* [.travis.yml example](https://github.com/ingenue/hunter/blob/4f3b76832d2404c90af98c2557ec06ec7da9eb06/.travis.yml)

AppVeyor
--------

Use [this form](https://ci.appveyor.com/tools/encrypt) to encrypt your password. I.e. put `very-secured-password` to this form, run `Encrypt` and copy/paste results into your `appveyor.yml` (note that you should be logged in as an **owner** of repository):

```
environment:
  global:
    GITHUB_USER_PASSWORD:
      secure: 2Sd...g==
  matrix:
    - TOOLCHAIN=...
      PROJECT_DIR=...

    - TOOLCHAIN=...
      PROJECT_DIR=...
```

* [appveyor.yml example](https://github.com/ingenue/hunter/blob/4f3b76832d2404c90af98c2557ec06ec7da9eb06/appveyor.yml)

Environment notes
-----------------

* Xcode 6.1 used by default on Travis CI:
 * [The OS X Build Environment](https://docs.travis-ci.com/user/osx-ci-environment/#Xcode)
 * [iOS 8.1 SDK is default for Xcode 6.1](https://github.com/ruslo/polly/wiki/Toolchain-list#ios)
 * [Xcode 6.1 direct download link](http://adcdownload.apple.com/Developer_Tools/xcode_6.1/56841_xcode_6.1.dmg)

* Xcode 7.3.1 used for `osx_image: xcode7.3` on Travis CI:
 * [Xcode 7.3.1 image](https://docs.travis-ci.com/user/osx-ci-environment/#Xcode-7.3)
 * [iOS 9.3 SDK is default for Xcode 7.3](https://github.com/ruslo/polly/wiki/Toolchain-list#ios)
 * [Xcode 7.3.1 direct download link](http://adcdownload.apple.com/Developer_Tools/Xcode_7.3.1/Xcode_7.3.1.dmg)

* Docker can be used for reproducing Travis CI Linux environment:
 * Install Docker on Ubuntu: https://docs.docker.com/engine/installation/linux/ubuntulinux/
 * Pull image and run container by (see [details](https://github.com/hunter-packages/travis-linux-docker)):
```shell
> docker pull quay.io/ruslo/hunter-travis # pull/update image
> docker run -it quay.io/ruslo/hunter-travis bash
travis@...:~$ (cd polly && git pull) # fetch last changes, note that branch "develop" is used!
travis@...:~$ (cd hunter && git pull) # - // -
travis@...:~$  cd hunter && TOOLCHAIN=gcc-4-8 PROJECT_DIR=examples/GTest ./jenkins.py --verbose --clear-except
```
Starting GUI:
```shell
> xhost +
> docker run -it -e DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix quay.io/ruslo/hunter-travis bash
travis@...:~$ firefox
```
