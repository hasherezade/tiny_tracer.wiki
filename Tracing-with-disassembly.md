By default the tracelog contains only specific events, such as API calls.
However, we may also use it to print disassembly of each executed instruction.

Using this feature may slow down the tracing significantly, so it is advised to use it with moderation, only within limited ranges.

It can be enabled by modifying [TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file#disasm_start-disasm_stop)