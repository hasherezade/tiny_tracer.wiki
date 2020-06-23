By default the traced module is the **main executable** (`TARGET_APP`). <br/>
However, TinyTracer allows you to choose explicitly the module that you want to trace. For example, you may trace a DLL that is running within your main executable. <br/>
You can change it by editing the option (`TRACED_MODULE`) in [`run_me.bat`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/run_me.bat).

You will see the line:

```
rem TRACED_MODULE - by default it is the main module, but it can be also a DLL within the traced process
set TRACED_MODULE=%TARGET_APP%
```

You need to change the traced module to your DLL, i.e.:

```
rem TRACED_MODULE - by default it is the main module, but it can be also a DLL within the traced process
set TRACED_MODULE=user32.dll
```
