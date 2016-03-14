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



