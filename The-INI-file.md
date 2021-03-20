Some settings can be configured with the help of INI file. The default version of this file can be found in the [install32_64](https://github.com/hasherezade/tiny_tracer/tree/master/install32_64) directory.

[TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/TinyTracer.ini):

```ini
ENABLE_SHORT_LOGGING=True
FOLLOW_SHELLCODES=1
;FOLLOW_SHELLCODES:
; 0 :trace only the main target module
; 1 : follow only the first shellcode called from the main module
; 2 : follow also the shellcodes called recursively from the the original shellcode
; 3 : follow any shellcodes
TRACE_RDTSC=False
LOG_SECTIONS_TRANSITIONS=True
LOG_SHELLCODES_TRANSITIONS=True
```
