By default the tracelog contains only specific events, such as API calls.
However, we may also use it to print disassembly of each executed instruction.

Using this feature may slow down the tracing, and make the log very noisy - so it is advised to use it with moderation, only within limited ranges.

It can be enabled by modifying [TinyTracer.ini](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file#disasm_start-disasm_stop), and setting the range by editing `DISASM_START` and `DISASM_STOP`. Both offsets are RVA, relative to the main traced module, and need to be given as hexadecimal numbers.


The disasm log will start when the `DISASM_START` is hit, and follow into all the watched regions (including shellcodes), till the `DISASM_STOP` is hit. If the `DISASM_STOP` is 0 (undefined) the disassembly will continue till the end of the execution. If `DISASM_START` is 0 (undefined) the feature will be disabled.

_Example:_

TinyTracer.ini (fragment):

```ini
...
DISASM_START=10e4
;DISASM_START (hex):
; An RVA in the traced module from which the disasm should start
DISASM_STOP=0
;DISASM_STOP (hex):
; An RVA in the traced module on which the disasm should end
```
Tracelog (fragment):
```
24f;section: [.text]
1426;[.text] -> [.plt.sec]
10e0;section: [.plt.sec]
10e4;[0] bnd jmp qword ptr [rip+0x2ebd] # disasm start
10e4;libc.so.puts
142b;section: [.text]
142b;[0] mov rax, 0xed7adb5afee109e7
1435;[0] mov rdx, 0x8016895bec34971e
143f;[0] mov qword ptr [rbp-0x40], rax
1443;[0] mov qword ptr [rbp-0x38], rdx
[...]

```

The disasm line is defined as:

```
[RVA];[[ThreadID]] [disasm line]
```

### Dumping the context

Sometimes, in addition to traced instructions, we want to see what were the values of the registers at particular line. It can be added by enabling the option:

```ini

DISASM_CTX=False
;DISASM_CTX:
; When in disasm mode: show the registers changed by every instruction
```