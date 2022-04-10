Tracing syscalls can be enabled in [TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file), by setting:

```ini
TRACE_SYSCALL=True
```

Tracing parameters of selected syscalls can be enabled similarly to [tracing parameters of functions](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-parameters-of-functions), by editing `params.txt`.

Example:
```txt
<SYSCALL>;0x36;4
<SYSCALL>;0x20;2
```