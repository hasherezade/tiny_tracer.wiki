Sometimes calls to local functions are performed in indirect way: using dynamically retrieved address rather than a hardcoded one.

For example:

```asm
CALL DWORD PTR [EAX + 8]
```
```asm
CALL EAX
```

This may happen if the called function is virtual. 

Such calls are also common in obfuscated code. The address where the execution is redirected may be calculated at runtime, using some additionally obfuscated functions.

This can make the execution very difficult to follow - especially static analysis.

In order to help resolving this problem, Tiny Tracer allows to log the addresses that has been called indirectly within the traced application.
This feature can be enabled in the [INI file](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file#log_indirect_calls)

