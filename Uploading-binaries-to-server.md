Overview
--------

It is possible to upload Hunter binary cache to the server. This job can be done using Python script `maintenance/upload-cache-to-github.py` (which may be called by `jenkins.py --upload`). Note that downloading from server done by `file(DOWNLOAD ...)` CMake commands, so client is still CMake-only based.

For now only GitHub hosting supported. All big raw `*.tar.bz2` archives uploaded as assets to release with name `cache` (directory layout doesn't matter) and all small text files with meta information uploaded directly to branch `master` (directory layout matters) (see [hunter-cache](https://github.com/ingenue/hunter-cache) as example).

Extra servers can be added by modifying variable `HUNTER_CACHE_SERVERS` before `HunterGate` command:

```cmake
list(APPEND HUNTER_CACHE_SERVERS "https://github.com/ingenue/hunter-cache")
HunterGate(URL ... SHA1 ...)
```

If you want to check that there is no 3rd party builds triggered by cmake and all packages downloaded from server you can use [HUNTER_DISABLE_BUILDS](https://github.com/ruslo/hunter/wiki/usr.variables#hunter_disable_builds) variable.

CI -> GitHub
------------

Uploading from CI servers like Travis or AppVeyor require to store password as an environment variable `GITHUB_USER_PASSWORD` (note that you can create separate "bot" account to manage all this stuff).

Travis CI
=========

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
========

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


