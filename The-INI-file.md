Some settings can be configured with the help of INI file. The default version of this file can be found in the [install32_64](https://github.com/hasherezade/tiny_tracer/tree/master/install32_64) directory.

[TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/TinyTracer.ini):

```ini
ENABLE_SHORT_LOGGING=True
FLUSH_INTERVAL=1
;FLUSH_INTERVAL
; Automatic log flush interval in seconds.
; -1 disables auto flush, 0 flushes every write.
USE_DEBUG_SYMBOLS=False
FOLLOW_SHELLCODES=1
;FOLLOW_SHELLCODES:
; 0 : trace only the main target module
; 1 : follow only the first shellcode called from the main module
; 2 : follow also the shellcodes called recursively from the the original shellcode
; 3 : follow any shellcodes
FOLLOW_CHILDPROCESSES=False
TRACE_RDTSC=False
TRACE_INT=False
TRACE_SYSCALL=True
LOG_SECTIONS_TRANSITIONS=True
LOG_SHELLCODES_TRANSITIONS=True
LOG_INDIRECT_CALLS=False
HEXDUMP_SIZE=8
HOOK_SLEEP=False
SLEEP_TIME=10
STOP_OFFSET_TIME=30
;STOP_OFFSET_TIME (dec): 
; For how many seconds the execution should pause on a stop offset (defined by stop_offsets.txt)
DISASM_CTX=False
;DISASM_CTX:
; When in disasm mode: show the registers changed by every instruction
DISASM_DEPTH=3
;DISASM_DEPTH
; 0 : disabled (the file *.disasm_range.csv will be ignored)
; 1 : only instructions within the linear range will be traced
; 2 : follow into the calls and log transitions outside of the scope
; 3 : follow the new threads created by the traced range
ANTIDEBUG=0
;ANTIDEBUG: (Windows only)
; 0 : Disabled
; 1 : Standard
; 2 : Deep (may lead to some false positives)
ANTIVM=0
;ANTIVM: (Windows only)
; 0 : Disabled
; 1 : Standard
; Settings for ANTIVM enabled:
EMULATE_HYPERV=False
; Settings for ANTIDEBUG enabled:
EMULATE_SINGLE_STEP=True
;EMULATE_SINGLE_STEP:
; On True: when the trap flag was set, throw the SINGLE_STEP exception
; On False: the trap flag will be removed and ignored (no exception)
LOG_RETURN_VALUE=False
FOLLOW_ARGS_RETURN=False
PARSE_EXPORTS=False
;PARSE_EXPORTS:
; Enable manual exports parsing on module load (from a file). Helpful if in-memory headers were corrupt.
VOLUME_ID=0
;VOLUME_ID(hex) (Windows only)
; If set, the value will be used as VolumeSerialNumber
```

You may change the default path to your INI file by editing the variable `SETTINGS_FILE`:
+ On Windows: in [`run_me.bat`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/run_me.bat).

Example:

```bat
rem The ini file specifying the settings of the tracer
set SETTINGS_FILE=%PIN_TOOLS_DIR%\TinyTracer.ini
```

+ On Linux: in [`tiny_runner.sh`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/tiny_runner.sh). 

Example:

```bash
SETTINGS_FILE=$PIN_CONFIGS_DIR"/TinyTracer.ini"
```

## Options

### `ENABLE_SHORT_LOGGING`

This option accepts boolean values. In case if it is **disabled**, full path of the DLL is logged. Example:

```
4934b;called: C:\Windows\SysWOW64\kernel32.dll.GetProcAddress
```

Otherwise only the DLL name is logged:

```
4934b;kernel32.dll.GetProcAddress
```

### `FLUSH_INTERVAL`

This option defines an interval in which the trace output will be forced to be written into the TAG file. 

It is defined in seconds (default: 1 second). If the interval is disabled `(-1)` the file is written at the end of the execution. If the interval is set to `0`, it is written on every single log entry. Too small interval may slow down the tracing. Use it only if you need to follow the tracelog in real time.

### `USE_DEBUG_SYMBOLS`

This option accepts boolean values. In case if it is **disabled**, the functions names are resolved basing on the module's exports table only.

When **enabled**, debug symbols will be used (if accessible). In this mode, functions names are also automatically demangled.

### `FOLLOW_SHELLCODES`

Allows to enable various degrees of shellcode tracing. More details explained [here](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-shellcodes)

### `FOLLOW_CHILDPROCESSES`

This option accepts boolean values. In case if the option is enabled, any child process that is created by the traced process will be traced too, with the same Pin commandline as the main process. The traced module will be the same as the traced module of the initial process. The tracelog of each process will be created with appropriate PID, in the format `[module_name].[pid].tag`.

### `TRACE_RDTSC`

Log occurrences of the [RDTSC](https://c9x.me/x86/html/file_module_x86_id_278.html) instruction (which is often used to detect that process is being watched/debugged).

*By default, TinyTracer tries to bypass the anti-tracing check based on RDTSC, yet it does not log the occurrence of this instruction, in order to avoid possible noise.*

### `TRACE_INT`

Log occurrences of interrupts.

### `TRACE_SYSCALL`

Enable tracing syscalls. More information [here](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-syscalls).

### `LOG_SECTIONS_TRANSITIONS`

Log the offsets where the execution switches between one section of the traced module and another.

Example - fragment of the log made with this option **enabled**:

```
1b41d;called: C:\Windows\SysWOW64\kernel32.dll.HeapDestroy
17012;[.vmp0] -> [.vmp1]
8b38e;section: [.vmp1]
a3f70;[.vmp1] -> [.vmp0]
16ff2;section: [.vmp0]
17012;[.vmp0] -> [.vmp1]
a3f72;section: [.vmp1]
8ce24;called: C:\Windows\SysWOW64\kernel32.dll.LocalFree
a3f70;called: C:\Windows\SysWOW64\kernel32.dll.ExitProcess
```

We can see the execution going back and forth between two sections: `.text` and `.vmp0`. This characteristics is common for protectors using virtualization.

If we disable this option, we won't see those transitions anymore. Example:

```
1b41d;called: C:\Windows\SysWOW64\kernel32.dll.HeapDestroy
8ce24;called: C:\Windows\SysWOW64\kernel32.dll.LocalFree
a3f70;called: C:\Windows\SysWOW64\kernel32.dll.ExitProcess
``` 

### `LOG_SHELLCODES_TRANSITIONS`

Log the offsets where the execution switches between one shellcode and another.

### `HEXDUMP_SIZE`

How long will be the hexdump printed after the pointer (while [tracing parameters](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-function-input-and-output)).

Example - a hexdump of the length 8:

```
Arg[0] = ptr 0x76fb0000 -> {MZ\x90\x00\x03\x00\x00\x00}
```
Printable characters are dumped as literals, while non-printable, in form: `\x{hex:ASCII value}`.

### `HOOK_SLEEP`

_WARNING: This feature is currently implemented for Windows only_

Enable `NtDelayExecution` hook, which allows you to change the slept time. In order to enable, set:

```ini
HOOK_SLEEP=True
```

### `SLEEP_TIME`

Sleep time in milliseconds (active if `HOOK_SLEEP` is enabled). This value will replace the original sleep time in all the hooked functions (which call `NtDelayExecution`).

### `STOP_OFFSET_TIME`

Wait time in seconds. If the list of stop offsets is defined, this option specifies for how long an execution should pause on a single offset.
Details described here: [Stop Offsets](https://github.com/hasherezade/tiny_tracer/wiki/Stop-offsets) 

### `DISASM_DEPTH`, `DISASM_CTX`

Settings for disassembly dumping. 
Details described here: [Tracing with disasembly](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-with-disassembly)

### `LOG_INDIRECT_CALLS`

Allows to log indirect calls (and jumps) to local functions. More information [here](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-local-indirect-branching).

### `ANTIDEBUG`

_WARNING: This feature is currently implemented for Windows only_

Log occurrences of selected AntiDebug techniques. The occurrences are tagged with `[ANTIDEBUG]` label. May contain links to materials describing a corresponding technique. Example:

```
309a39;section: [.vmp2]
3dcccb;kernel32.LocalAlloc
3db8e6;[ANTIDEBUG] --> PEB!BeingDebugged accessed
3dcc56;ntdll.ZwQueryInformationProcess
3dcc58;[ANTIDEBUG] --> ^ ntdll!NtQueryInformationProcess (ProcessDebugPort);https://anti-debug.checkpoint.com/techniques/debug-flags.html#using-win32-api-ntqueryinformationprocess-processdebugport
3df7e2;ntdll.ZwQueryInformationProcess
3df7e4;[ANTIDEBUG] --> ^ ntdll!NtQueryInformationProcess (ProcessDebugObjectHandle);https://anti-debug.checkpoint.com/techniques/debug-flags.html#using-win32-api-ntqueryinformationprocess-processdebugobjecthandle
3dcccb;ntdll.NtSetInformationThread
```

When run in this mode, tracer will also attempt to autoremove the Trap Flag (to bypass the technique that interrupts the tracing).

Supported options:

| Value  | Meaning  |
| ------ |:---------|
| 0      | Disabled |
| 1      | Standard |
| 2      | Deep (may lead to some false positives) |

When the Deep mode is enabled, tracer will also accelerate time retrieved by `GetTickCount`/`GetTickCount64`.

### `ANTIVM`


_WARNING: This feature is currently implemented for Windows only_

Log occurrences of selected AntiVM techniques. The occurrences are tagged with `[ANTIVM]` label. May contain links to materials describing a corresponding technique. Example:

```
3002;fastprox.[??0CWbemGuidToClassMap@@QEAA@XZ+700]*
305f;fastprox.[?GetInstanceObject@CWbemObjectArrayPacket@@AEAAJAEAVCWbemObjectPacket@@PEAPEAUIWbemClassObject@@AEAVCWbemClassCache@@@Z+550]*
3d21;fastprox.?Get@CWbemObject@@UEAAJPEBGJPEAUtagVARIANT@@PEAJ2@Z
3d23;[ANTIVM] --> ^ WMI query - device ID;https://evasions.checkpoint.com/techniques/wmi.html#generic-wmi-queries
baa0;msvcrt.wcsstr
```

Supported options:

| Value  | Meaning  |
| ------ |:---------|
| 0      | Disabled |
| 1      | Standard |

_This feature is a work in progress._

### `EMULATE_HYPERV` (Windows only)

_Works if ANTIVM is enabled._ By default, if ANTIVM is enabled, TinyTracer will modify the output of CPUID to hide VM-related artifacts. However, if `EMULATE_HYPERV` is enabled, it will instead emulate a machine with HyperV enabled (modify the CPUID to impersonate HyperV). This option may be helpful in bypassing VMProtect. It forces the VMProtect-stub to choose a different execution path, that may allow for easier bypass.

### `EMULATE_SINGLE_STEP`

_Works if ANTIDEBUG is enabled._ Defines how TinyTracer will behave if the TrapFlag was set.

| Value  | Meaning  |
| ------ |:---------|
| True  | throw the SINGLE_STEP exception after the trap flag |
| False | remove and ignore the trap flag (no exception) |

Setting the option `EMULATE_SINGLE_STEP` to False may help bypassing some variants of VMProtect.

### `LOG_RETURN_VALUE`

Log return value of selected functions ([details](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-function-input-and-output#watching-function-returns)).

### `FOLLOW_ARGS_RETURN`

Log output values of arguments passed to the defined functions ([details](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-function-input-and-output#watching-arguments-modified-by-the-function)).

### `PARSE_EXPORTS` (Windows only)

Load definitions of the exported functions by parsing the module file on the disk. This option may be helpful while tracing malware that obfuscate called APIs by corrupting export tables of modules in memory.

### `VOLUME_ID` (Windows only)

Allows to manually set `VolumeSerialNumber` that will be retrieved by functions such as [`GetVolumeInformationA`](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getvolumeinformationa)/[`GetVolumeInformationW`](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-getvolumeinformationw).

Example:
```ini

VOLUME_ID=0x12345678
```
will cause `GetVolumeInformationW` argument `lpVolumeSerialNumber` to be filled with `0x12345678`. 

This feature may be helpful while tracing malware that is tied to a specific volume ID.

If this value is set to 0, the default value is used.
