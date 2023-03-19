Tracing syscalls can be enabled in [TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file), by setting:

```ini
TRACE_SYSCALL=True
```

analogously, it can be disabled by:

```ini
TRACE_SYSCALL=False
```

### Enabling syscall parameters watch

Tracing parameters of selected syscalls can be enabled similarly to [tracing parameters of functions](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-parameters-of-functions).

In order to enable this option, you need to:

1. Create a list of syscalls that you want to watch, in the following format:

```
<SYSCALL>;[syscal number];[params_count]
```


Example:
```txt
<SYSCALL>;0x36;4
<SYSCALL>;0x20;2
```

2. Append it to the same file that is used to [watch parameters of functions](https://github.com/hasherezade/tiny_tracer/wiki/Tracing-parameters-of-functions), i.e. [`params.txt`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/params.txt).

