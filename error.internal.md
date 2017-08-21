### *What happens*

* Any CMake fatal error with message `[hunter ** INTERNAL **] ...`

### *What to do*

* File a [bug](https://github.com/ruslo/hunter/issues/new) report please

### *Known issues*

#### OpenSSL disabled in CURL

```
error: downloading
'https://...' failed

  status_code: 1
  status_string: "Unsupported protocol"
  log: Protocol "https" not supported or disabled in libcurl

Closing connection -1
```
Follow this instruction to build CURL with OpenSSL support:
* https://github.com/ruslo/hunter/issues/328#issuecomment-198672048
