##### *What happens*

* CMake fatal error with message `[hunter ** FATAL ERROR **] Waiting for self directory`

##### *What to do*

* Looks like you abort the hunter build (see [synchronization rationale][1]). Remove [lock-directory][2] and run the build again
* If none of the hunter builds was aborted please file a [bug][3] with detailed reproduce info.

[1]: https://github.com/ruslo/hunter/wiki/Rationale#synchronization
[2]: https://github.com/ruslo/hunter/wiki/EP_BASE-layout#directory-lock
[3]: https://github.com/ruslo/hunter/issues/new