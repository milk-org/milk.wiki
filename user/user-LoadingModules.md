# Loading, Creating Additional Modules



---

Users can create additional modules, and following a few milk-specific conventions, link their functions to the milk CLI. Additional modules can be added to the existing build process or compiled separately and then loaded at runtime.



---


# 1. Overview


milk is organized in modules, each compiled as a shared object and loaded at runtime.

## 1.1. Compiling

While milk comes with its own set of modules, others can be added at runtime. Modules that conform to milk specifications can be downloaded and added by following these steps:

```bash
# execute these commands from the source root directory (for example ~./milk/)
# move to source subdir, where module directories are located
cd ./src

# Download a new module
git clone https://github.com/milk-org/NewModuleName

# move to build directory
cd ../_build

# Compile
# any module within ./src will be compiled
cmake ..

# compile and install
sudo make install
```

## 1.2. Runtime linking

Note that the commands above will compile the module into a shared object, but it will not be loaded by default at runtime. There are 4 options to load the module into the milk executable, detailed in the following section. For example, the new module may be loaded within the milk command line interface as follows:

```
# start milk
milk

# load module from command line interface
milk > mload milkNewModuleName

# check list of modules. NewModuleName should appear
milk > m?
```

## 1.3. A simple example

milk includes an example module, which is not compiled or linked by default, to demonstrate how to write and add modules.

The example module is in directory 'src/milk_module_example' :

```bash
cd src/milk_module_example
ls
	CMakeLists.txt
	create_example_image.c
	create_example_image.h
	milk_module_example.c
	milk_module_example.h
	... additional .c and .h files
```


Check the source code (well documented) to see how modules are written. To compile :

```bash
cd _build
cmake .. -DEXTRAMODULES="milk_module_example"
make
sudo make install
```

Lets run it :

```
# start milk
milk

# load module. Note that _s are removed from name
# milk> mload milkmoduleexample
# Alternatively, load module as "mex" (short for module example)
milk > mloadas milkmoduleexample mex

# check we have it
milk > m?

# run the test function, which creates an image
# note you can tab complete after typying "mex." to list functions
milk > mex.func1 im1 1.2

# check the image is in memory
milk > listim
```



# 2. Linking Modules to CLI


## 2.1. Automatic linking from `./milklib/` directory

Any shared object in the local `./milklib/` subdirectory of source code will be loaded upon startup.

Exzmple customization based on milklib content:
```
mkdir milklib
cd milklib
ln -s /usr/local/milk/lib/libmilkmoduleexample.so libmilkmoduleexample.so
cd ..

# Will load example module
milk
```



## 2.2. Linking module from within CLI with soload

Pre-compiled modules can be linked with the `soload` command within the CLI:

```
milk > soload <fullsoname>
```

The `fullsoname` is the shared object file name, path relative to current directory. For example "../mylib/myodule.so".

Provided that the module follows milk conventions, linking the module will add the corresponding functions to the CLI. This can be checked by probing the module functions:

```
milk > m?                # lists linked modules
milk > m? <ModuleName>   # lists CLI commands in the module
```

## 2.3. Linking module from within CLI with mload

By default, modules shared objects are installed in `/usr/local/milk/lib`, and are named `libmilk<ModuleName>.so`.
With these assumptions satisfied, modules can be linked from within the CLI with the `mload` command:

```
milk > mload milk<ModuleName>
```

Alternatively, a short name can be specified

```
milk > mloadas <ModuleName> <shortname>
```

Module functions are called from the command line interface prompt:

```
milk > <shortname>.<functionname> <arguments...>
```


## 2.4. Using environment variable `CLI_ADD_LIBS` to link shared objects

Upon startup, milk will read the CLI_ADD_LIBS environment variable to link shared objects. For example:

```bash
CLI_ADD_LIBS="/usr/local/milk/lib/libMyFirstModule.so /usr/local/milk/lib/libMySecondModule.so" milk
```

will link modules `MyFirstModule` and `MySecondModule`.

@note Shared object names can be separated by space, semicolumn, or comma.





---


# 3. Writing and Compiling Modules



## 3.1. Principles

Modules that are always loaded upon startup are explicitely listed in CLImain.c. Additional modules may be loaded using the C dlopen() command.
The library should include a function `initlib_<modulename>` to be executed when the module is loaded.
This function should register functions to the command line interface, as done for all other modules that are part of the distribution.

\see http://www.linux-mag.com/id/1028/ for instructions to create shared libraries that can be loaded as modules.
\see https://www.gnu.org/software/automake/manual/html_node/Libtool-Convenience-Libraries.html



## 3.2. Adding modules to the main package compilation

The preferred way to add modules is to have them within the main source code directory alongside default modules, following the same conventions and locations as the default modules.
A new module should then have the following files in the `./src/<ModuleName>/` directory:

- `CMakeLists.txt` file
- source code files (.c and .h files)


To compile the module and its dependencies:

```bash
cmake --build . --target milkmoduleexample
```





## 3.3. Adding new module to github

We assume here that you have created a module and you would like to push it to the main github package org (we assume here milk-org).

```bash
# First, create the repo in github, then run the following commands:
cd ./MyModuleName/
git init
git add .
git commit -m "First commit"
git remote add origin https://github.com/milk-org/MyModuleName

# Create repo on github, then ...
git push --set-upstream origin main
# Now we create dev branch
git checkout -b dev
git push --set-upstream origin dev
```





---


