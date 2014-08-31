##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] Junction point creation failed`

##### *What to do*

* [Windows junctions](https://en.wikipedia.org/wiki/NTFS_junction_point) is a workaround for error `path too long`. Junction created by command `mklink /J dir-A dir-B` and looks like this command failed. Rerun hunter with [HUNTER_STATUS_DEBUG](https://github.com/ruslo/hunter/wiki/CMake-Variables-%28User%29#hunter_status_print) option `ON` and check the directories that used:
```bash
[hunter **DEBUG**] Create windows junction:
[hunter **DEBUG**]   from: <path-to-dir-A>
[hunter **DEBUG**]   to: <path-to-dir-B>
```

Run command `mklink /J <path-to-dir-A> <path-to-dir-B>` manually and fix the reason of failure.