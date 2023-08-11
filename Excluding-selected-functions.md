In some cases, we want to exclude specific functions from tracing, in order to reduce the noise.
We can do it by defining a list of such functions in [`excluded.txt`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/excluded.txt).

The exclusions need to be defined in the following format (`;` is the delimiter):
```
{module};{function}
```

Example:

```
kernelbase;InitializeCriticalSectionEx
```

If the function is excluded, the call to it will not be listed in the `.tag` file. Also, the parameters of the function will not be dumped (even if it was defined in `params.txt`).
