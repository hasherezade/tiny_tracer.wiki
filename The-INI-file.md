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

### `ENABLE_SHORT_LOGGING`

This option accepts boolean values. In case if it is **disabled**, full path of the DLL is logged. Example:

```
4934b;called: C:\Windows\SysWOW64\kernel32.dll.GetProcAddress
```

Otherwise only the DLL name is logged:

```
4934b;kernel32.dll.GetProcAddress
```

### `FOLLOW_SHELLCODES`

Allows to enable various degrees of shellcode tracing. More details explained [here](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-shellcodes)

### `TRACE_RDTSC`

Log occurrences of the [RDTSC](https://c9x.me/x86/html/file_module_x86_id_278.html) instruction (which is often used to detect that process is being watched/debugged).

### `LOG_SECTIONS_TRANSITIONS`

Log the offsets where the execution switches between one section and another of traced module.

Example - fragment of the log made with this section **enabled**:

```
7e7ea;[.vmp0] -> [.text]
11dd;section: [.text]
1204;[.text] -> [.vmp0]
4bbaf;section: [.vmp0]
41b6c;called: C:\Windows\SysWOW64\user32.dll.GetUserObjectInformationW
7e7ea;[.vmp0] -> [.text]
11dd;section: [.text]
1204;[.text] -> [.vmp0]
```

### `LOG_SHELLCODES_TRANSITIONS`

Log the offsets where the execution switches between one shellcode and another.
