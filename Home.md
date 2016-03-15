_see a problem with this page? [edit it](Home/_edit) yourself or post an [issue](https://github.com/richfitz/rc2016/issues/new)_

# Are you OK?

If the commands below work for you, then you're set up correctly

```r
path <- tempfile()
dir.create(path)
devtools::with_lib(path, {
  devtools::install_github("richfitz/rc2016@install")
  library(rc2016)
})
```

which should print

```
Everything looks good to me
```

A warning saying

```
Warning message:
'devtools::with_lib' is deprecated.
Use 'withr::with_libpaths' instead.
```

is fine - it just means your version of devtools is nice and current and you would in a future version use `withr::with_libpaths` rather than `devtools::with_lib`.

# Packages

We're going to use `devtools` to make a number of things simpler, especially across different platforms.  Please install it beforehand with (from R)

```
install.packages("devtools")
```

For using R and C++ together we're going to use the `Rcpp` package, which can be installed with

```
install.packages("Rcpp")
```

# Compilers

Even if you have Visual Studio installed, you will need to install a new compiler.  This is because packages compiled to work with R must be compiled with the same compiler that R was compiled with, and R does not compile under Visual Studio.

In a terminal window (cmd.exe on Windows) run:

```
gcc --version
```

and if it doesn't issue an error you're probably good to go.

## Windows

Download [Rtools](https://cran.r-project.org/bin/windows/Rtools/).  You'll need the version that corresponds to your version of R.  Ideally you'll be running 3.2.x, in which case you can download [Rtools33.exe](https://cran.r-project.org/bin/windows/Rtools/Rtools33.exe).

* do not change the installation path of `c:\Rtools`.  In particular, you really need not to have spaces here or things will break.
* accept the defaults in the "select components" stage
* in the "select additional tasks" step, the box "Edit the system PATH" may be ticked.  The important thing is that `c:\Rtools\bin` and `c:\Rtools\gcc-4.6.3\bin` appear close to the beginning of this list (the exact gcc version may vary).

## Mac

You'll need to install Xcode, which can be done from the App Store.  On really old Mac versions you may have to create a developer account but I can't remember now.  Apple seems to change this on every version.

Next, you need to make the command line tools available.  This _also_ changes between versions and if you can't get it working let me know and I can write the instructions up here.

Some instructions covering various versions are [here](http://stackoverflow.com/a/9329325), but hopefully this will work (from the terminal):

```
xcode-select --install
```

**NOTE**: You will see documentation from apple saying "you don't need to install command line tools if you have installed Xcode".  This is a lie.

## Linux

You're probably good to go already.
