In some cases, we may want to pause the execution of the traced module (it can be done for variety of reasons, i.e. to dump the unpacked module, connect a debugger after the antidebug checks passed, and so on).

It is possible to define a list of such offsets where the TinyTracer will wait.

By default, this list is expected to be in [install32_64/stop_offsets.txt](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/stop_offsets.txt). The default path can be changed in [run_me.bat](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/run_me.bat) (Windows) or [tiny_runner.sh](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/tiny_runner.sh) (Linux), by editing analogous lines.

Stop offsets are defined as relative offsets within the traced module (RVA). We may also specify how many times the execution should stop at particular offsets (by default it is 0 - meaning infinite times).

