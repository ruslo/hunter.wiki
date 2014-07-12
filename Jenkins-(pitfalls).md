### Fetch failed (windows) #1 


* Error message

```
hudson.plugins.git.GitException: Failed to fetch from ...
Caused by: hudson.plugins.git.GitException: Command "git.exe clean -fdx" returned status code 1:
```

* Reason

Possible reason is that some internal paths from build directory is too long for windows

* Solution

Use native windows command `rmdir` before git checkout, for example python script which remove `_builds` directory
([plugin used](https://wiki.jenkins-ci.org/display/JENKINS/pre-scm-buildstep)):
```python
import os

if os.name == 'nt':
  # Fix windows error: `path too long`
  os.system('rmdir _builds /s /q')
```

### Fetch failed (windows) #2
* Same reason but another solution. Tune git: [windows path too long for git](http://stackoverflow.com/a/22831095/2288008)
