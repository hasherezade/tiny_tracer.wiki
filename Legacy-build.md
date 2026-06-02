Instructions for TinyTracer < [4.0](https://github.com/hasherezade/tiny_tracer/blob/4.0/). 

> [!NOTE]
> The last legacy version, maintaining compatibility with older versions of Windows is [3.2](https://github.com/hasherezade/tiny_tracer/blob/3.2/).

# On Windows

To compile Tiny Tracer, you need:
+ [Pin](https://software.intel.com/en-us/articles/pin-a-binary-instrumentation-tool-downloads) : a version relevant to the particular release (the last supported by TinyTracer < 4.0 is [3.31, MSVC](https://software.intel.com/sites/landingpage/pintool/downloads/pin-external-3.31-98869-gfa6f126a8-msvc-windows.zip))
  + If you need to use Pin >= 3.26 to Pin < 4.0, use [`TinyTracer.vcxproj`](https://github.com/hasherezade/tiny_tracer/blob/3.2/TinyTracer.vcxproj) - default
  + If you need to use Pin < 3.26, use [`TinyTracer_Pin3.25.vcxproj`](https://github.com/hasherezade/tiny_tracer/blob/3.2/TinyTracer_Pin3.25.vcxproj) - works for Pin: 3.19 - 3.25
  + If you need to use Pin < 3.19, use [`TinyTracer_Pin3.18.vcxproj`](https://github.com/hasherezade/tiny_tracer/blob/3.2/TinyTracer_Pin3.18.vcxproj) - works for Pin: 3.16 - 3.18
+ [Visual Studio](https://visualstudio.microsoft.com/downloads/) : minimum 2012

*NOTE: Since the version 3.20 Pin has dropped a support for old versions of Windows. If you need to use the tool on Windows lower than 8, try to compile it with Pin 3.19 (or below).*

## How to compile

Once you downloaded the PIN platform, you need to unpack it to your destination directory. The recommended path is `C:\pin`:

![install dir](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/install_dir.png)

You can use any path of your choice, just remember that it will cause you to have some additional work editing some paths during installation.

Once you have your PIN unpacked, you need to clone/copy the sources of tiny tracer into `\source\tools`. For the default configuration to work, the root directory of TinyTracer should be: `tiny_tracer`.

![tiny_tracer_copied](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/tiny_tracer_copied.png)

Now open the `TinyTracer.vcxproj` in Visual Studio.  For the purpose of backward compatibility, the project is targeted to Visual Studio 2012, but you can easily retarget it to any newer version. To do so, right click on the solution head, and choose `Retarget solution` from the menu.

![Retarget solution](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/retarget_solution.png)

Compile 2 versions of the `TinyTracer.dll`: 32 and 64 bit in a `Release` mode.

![Release mode](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/release_build.png)

After compiling the sources, you can use a batch script: [`move_dlls.bat`](https://github.com/hasherezade/tiny_tracer/blob/master/move_dlls.bat):

![move_dlls.bat](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/move_dlls.png)

The script will move both versions of the compiled DLL into the installation directory under the desired names: `TinyTracer32.dll` and `TinyTracer64.dll`.

![TinyTracer DLLs copied](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/dlls_copied.png)

After that, follow the [installation instructions](https://github.com/hasherezade/tiny_tracer/wiki/Installation#how-to-install).

