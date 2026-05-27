Tiny Tracer is a PIN tool, it means in order to run it you need Intel PIN platform.

Intel PIN is available for free [here](https://software.intel.com/en-us/articles/pin-a-binary-instrumentation-tool-downloads). PIN's license does not allow for distribution of the tools in a compiled form, that's why you need to compile them from the sources.

# On Windows

To compile Tiny Tracer, you need:
+  [Pin](https://software.intel.com/en-us/articles/pin-a-binary-instrumentation-tool-downloads): a version relevant to the particular release (the last tested was 4.2, LLVM clang-cl)
+  [MSYS2](https://www.msys2.org/)
+  `clang-cl`
+  Optional: [Visual Studio](https://visualstudio.microsoft.com/downloads/) (minimum 2019)

You can get `clang-cl` in one of two ways:
- **With Visual Studio**: Install the **C++ Clang tools for Windows** component via the Visual Studio Installer. The compiler will be at:
  `C:\Program Files\Microsoft Visual Studio\20xx\<edition>\VC\Tools\Llvm\x64\bin\clang-cl.exe`
- **Without Visual Studio**: Download and install the standalone LLVM package from [LLVM GitHub releases](https://github.com/llvm/llvm-project/releases) (look for `LLVM-<version>-win64.exe`). The compiler will be at:
  `C:\Program Files\LLVM\bin\clang-cl.exe`

> [!IMPORTANT]  
> If you need to build with PIN < 4.0, use the older versions of TinyTracer (< 4.0) that can be found in the [releases](https://github.com/hasherezade/tiny_tracer/releases), and follow the [Legacy Build instructions](https://github.com/hasherezade/tiny_tracer/wiki/Legacy-build).

## How to compile

**Prerequisites:**

1. Install the `mingw-w64-x86_64-make` package in MSYS2:
   ```
   pacman -S mingw-w64-x86_64-make
   ```

![install_mingw](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/install_mingw.png)

2. Download the required version of the PIN platform and unpack it to your destination directory. The recommended path is `C:\pin`:

![install dir](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/install_dir.png)

You can use any path of your choice, just remember that it will cause you to have some additional work editing some paths during installation.

3. Clone the tool repo into `\source\tools` inside your Pin root directory. For the default configuration to work, the root directory of TinyTracer should be: `tiny_tracer`.

![tiny_tracer_copied](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/tiny_tracer_copied.png)

**Command line build:**

1. Open the **MSYS2 MINGW64** shell and navigate to the project:
   ```
   cd /c/pin/source/tools/tiny_tracer
   ```

2. Make sure `clang-cl` is on your PATH:
   ```
   # If installed via Visual Studio:
   export PATH="/c/Program Files/Microsoft Visual Studio/2022/Community/VC/Tools/Llvm/x64/bin:$PATH"

   # If installed standalone:
   export PATH="/c/Program Files/LLVM/bin:$PATH"
   ```

3. Build:
   ```
   bash make_mingw.sh
   ```
The script automatically builds both version of the tool: 32 and 64-bit, and copies them into the installation directory: [`install32_64`](https://github.com/hasherezade/tiny_tracer/tree/master/install32_64) under the desired names: `TinyTracer32.dll` and `TinyTracer64.dll`.

![TinyTracer DLLs copied](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/dlls_copied.png)

If you compile them on your own, without using the script, you must copy the binaries manually.

**Using Visual Studio as IDE (optional):** 

Open the `tiny_tracer` folder via **File -> Open -> Folder**. The included [`CppProperties.json`](https://github.com/hasherezade/tiny_tracer/blob/master/CppProperties.json) and [`tasks.vs.json`](https://github.com/hasherezade/tiny_tracer/blob/master/tasks.vs.json) provide IntelliSense and build integration. The build still goes through the makefile - Visual Studio is used only as an editor.

First, select the version that you want to build:

![vs_select_config](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/vs_select_config.png)

Run the build from the context menu at the root of the project:

![vs_build](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/vs_build.png)

If the build was successful you will see the information about it in the "Output":

![vs_build_ok](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/vs_build_ok.png)

Once you built both 32 and 64-bit version, run the installation script to copy the DLLs into the [`install32_64`](https://github.com/hasherezade/tiny_tracer/tree/master/install32_64) directory:

![vs_install](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/vs_install.png)

If the installation was successful, you will see the information about it in the "Output":

![vs_tt_installed](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/vs_tt_installed.png)

## Adding to the context menu

The TinyTracer can be added to the context menu, so that you can trace conveniently any executable of your choice. 
If your PIN platform is in `C:\pin`, you don't have to make any changes in the scripts.

Go to the directory `install32_64`, where the installation toolkit is located.

If you had the TinyTracer already installed, make sure that you remove the previous installation by running [`delete_menu.reg`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/delete_menu.reg) before you continue.

Then, read the [`README.md`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/README.md), to confirm that all the paths are set valid. If everything is OK, you can run the [`add_menu.reg`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/add_menu.reg) in order to add your PIN tracer to the context menu.

As a result you should see the additional option `Run with PIN (Tiny Tracer)`:

![PIN in the context menu](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/run_with_pin.png)

### Demo

If the setup was correct, running the executable with PIN will cause a similar info to show up:

![tracing](https://raw.githubusercontent.com/wiki/hasherezade/tiny_tracer/images/tracing.png)

As the execution progress, the log will be saved in a file with a `.tag` extension.

For viewing the log in real-time I recommend [Baretail](https://www.baremetalsoft.com/baretail/).

Follow the [configuration instructions](https://github.com/hasherezade/tiny_tracer/wiki/Installation#how-to-configure) in order to enable/disable needed features.

## Attaching to an existing process

Running the application via Pin is possible with the help of the installed menu. However, sometimes we may need to attach to already running application. It can be done with the help of the script [`pin_attach.bat`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/pin_attach.bat).

The script should be run from a commandline, and provided two parameters:
+ a path to the module (within the given process) that we want to trace
+ a target PID

Example:

```cmd
C:\pin\source\tools\tiny_tracer\install32_64>pin_attach.bat "C:\Users\tester\Desktop\test_app.exe" 8924
```

# On Linux

To compile Tiny Tracer, you need:
+ [Pin](https://software.intel.com/en-us/articles/pin-a-binary-instrumentation-tool-downloads) : a version relevant to the particular release (the last tested was 4.2)
+ `g++`, `make`


## How to compile

Once you downloaded the PIN platform, you need to unpack it to your destination directory. The recommended path is `$HOME/pin`.

```bash
cd $HOME/pin
~/pin$ ls
doc  extras  ia32  intel64  licensing  pin  pin.sig  README  source
```

Once you have your PIN unpacked, you need to clone/copy the sources of tiny tracer into `/source/tools`. For the default configuration to work, the root directory of TinyTracer should be: `tiny_tracer`.

```bash
~/pin/source/tools/tiny_tracer$ ls
FuncWatch.cpp  makefile.rules  move_dlls.bat    Settings.cpp            TinyTracer.vcxproj  Util.h
FuncWatch.h    make_linux.sh   ProcessInfo.cpp  Settings.h              TraceLog.cpp
install32_64   ModuleInfo.cpp  ProcessInfo.h    TinyTracer.cpp          TraceLog.h
makefile       ModuleInfo.h    README.md        TinyTracer.old.vcxproj  Util.cpp
```
In order to automatically build both 32 and 64 bit version, and place them in the required directory (`install32_64` ), you can use the script [`make_linux.sh`](https://github.com/hasherezade/tiny_tracer/blob/master/make_linux.sh):

```bash
~/pin/source/tools/tiny_tracer$ ./make_linux.sh 
```

If the compilation was successful, two output directories have been created: `obj-intel64` and `obj-ia32`. Each of them should contain `TinyTracer.so`. The script will automatically copy each version of TinyTracer into `install32_64` directory, under the names, appropriately, `TinyTracer32.so` and `TinyTracer64.so`.
 
If everything went fine, the script will finish its execution with printing:

```bash
[+] 64 bit build ok.
[+] 64 bit install ok.
[+] 32 bit build ok.
[+] 32 bit install ok.
```

## How to install

Assuming that you built TinyTracer with `make_linux.sh` and you have both components in place, now you can trace applications using [`tiny_runner.sh`](https://github.com/hasherezade/tiny_tracer/blob/master/install32_64/tiny_runner.sh). If you didn't change the recommended path, this script does not require any modifications. Otherwise you need to edit the paths within a script accordingly.

The script contains absolute paths to all the components, so it can be copied to any directories of your choice.

In order to make PIN tracing available from any directory (without the need of copying the script), you can add a symbolic link to your local `bin` directory:

```bash
ln -s $HOME/pin/source/tools/tiny_tracer/install32_64/tiny_runner.sh ~/bin/tiny_runner.sh
```

Optionally, you can also create a link to the directory with `tiny_tracer` configuration, to have an easy access to them. For example:

```bash
ln -s $HOME/pin/source/tools/tiny_tracer/install32_64/ $HOME/Desktop/install32_64
```
### Demo

Example of tracing:

```bash
~/Desktop/pin_tests$ tiny_runner.sh ./demo
```
```
Linux runner for Tiny Tracer
Usage: <target_app> [target_module*]
*-optional; default: target app's main module
Traced App: ./demo
Traced Module Name: demo
The app is 64 bit.
Watch 5 functions
Watch 0 syscalls
===============================================
This application is instrumented by TinyTracer v.2.2
Tracing module: demo
See file ./demo.tag for analysis results
===============================================
Hello World!
```

As the execution progress, the log will be saved in a file with a `.tag` extension.

# How to configure

You can enable/disable features by editing [`TinyTracer.ini`](https://github.com/hasherezade/tiny_tracer/wiki/The-INI-file) located in the `install32_64` directory. Please follow the configuration details described in this Wiki.

