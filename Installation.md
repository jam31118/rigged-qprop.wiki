# Quick Start

After [installing git][git-install-ref] and [build tools](#install-build-tools),
``` bash
git clone https://github.com/jam31118/rigged-qprop

cd rigged-qprop
export QPROP_HOME=$(pwd)
export QPROP_DEP_DIR=$QPROP_HOME/dep

bash ./src/prereq/install.sh
bash ./src/prereq/download.sh

make -C ./src/main
```

In order to automatically set environment variables whenever you log in,
you might want to add something in a shell init file.

For example, the following may work for bash user:
``` shell
echo "export QPROP_HOME=$QPROP_HOME" >> ~/.bashrc
echo "export QPROP_DEP_DIR=$QPROP_DEP_DIR" >> ~/.bashrc
```

Instructions below are a bit more detailed explanation with examples.

# Assumption
You are using one of the Unix / Linux systems.

# Install build tools
If you use Debian / Ubuntu Linux,
``` shell
sudo apt update
sudo apt install gcc g++ autoconf make
```
Of course, equivalent commands are available for other Linux distribution.

If you don't have super user right, so that you cannot `sudo` command, 

ask system admistrator on this or consider building from source for each build tool.

# Get Source Code

## Install `git`
The source code can be downloaded (cloned) from GitHub.

We will use `git` to do so.
If you don't have `git`, first install it.

Useful installation guide can be found at 
[git website][git-install-ref]

## Clone source code
First, select directory in which the source code of `rigged-qprop` will be downloaded.

As an example, I will choose `/home/user/` as the directory.

In order to download the source code in the chosen directory,

enter the following command on your favorite terminal:

``` shell
cd /home/user
git clone https://github.com/jam31118/rigged-qprop.git
```

Then, your current directory should be the one you have chosen, like `/home/user/`, 

and a directory called `rigged-qprop` should appear in your directory.

You can check this by entering `ls` 
to list the contents of current directory, `/home/user/`.

# Set Environment Variables
You need to set two environment variables,
and it can be done like the following:

``` shell
export QPROP_HOME=/path/to/root/directory/of/cloned/repository
export QPROP_DEP_DIR=/path/in/which/dependencies/are/intalled
```

For example, since I cloned the source code into my favorite directory `/home/user/` 
during I was [getting source code](#clone-source-code)

my source code's directory is `/home/user/rigged-qprop`

Thus, my `$QPROP_HOME` variable should be set by:
``` shell
export QPROP_HOME=/home/user/rigged-qprop
```

For `$QPROP_DEP_DIR`, on the other hand, 
you can select a directory wherever you like as far as you can.

For example, I will set it like this:
``` shell
export QPROP_DEP_DIR=/home/user/dep
```

Also, in order to prevent error during compile time and/or run time,

it is recommended to [set `$LD_LIBRARY_PATH` environment variable](#library_file-not-found).


## For python support
In order to use python support e.g. using helper scripts written in python, there are several requirements.

### Required packages
- `matplotlib`
- `numpy`
- `scipy`
- `qprop`

all of these packages can be installed from official python repository `PyPI`, by entering: 

``` bash
pip install matplotlib numpy scipy qprop
```

User may have several options:

1. Use system-default python with all above-mentioned packages
2. Set environment variable `QPROP_PY_VENV_ACTIVATE_SCRIPT`


# Install Dependency
QPROP requires several other libraries to work properly.

Although you can install them one-by-one in a customized path,

an automatic installation of those dependencies is available, if you want, by entering:

``` shell
bash $QPROP_HOME/prereq/install.sh
```

the directory tree pointed by `$QPROP_DEP_DIR` should be like the following:

``` bash
$QPROP_DEP_DIR/
  boost/
  gsl/
  openmpi/
```

where subdirectories are intallation directory of each dependency.

For example, the directory tree of `gsl/` for GSL library, should be:

``` bash
$QPROP_DEP_DIR/
  gsl/
    bin/
    include/
    lib/
    share/
```

# Compiling Main Program
``` bash
cd $QPROP_HOME/src/main
make
```

# Getting PPP support
From [ppp-supported version of rigged-qprop](https://github.com/jam31118/rigged-qprop/commit/25d0791dc8cfe57f283dae5ccb81be4bf2d4ee90), it is possible to use paralleled post propagation routine, which boosts the propagation especially targeted for t-SURFF calculation.

In order to compile PPP, an additional library is required. Please follow the following steps for a moment. This will be replaced by [a set of automation tool](https://github.com/jam31118/rigged-qprop/issues/85) such as `autoconf`.

``` bash
# Get code for `matrix` library
cd $QPROP_HOME/dep
git clone git@github.com:jam31118/matrix

# Then, just compile as usual
make -C $QPROP_HOME/src/main
```
If it is done successfully, the binary file `ppp` will be generated under `$QPROP_HOME/bin`.

The above procedure can be done automatically by running:
``` bash
bash $QPROP_HOME/src/prereq/download.sh
```


# Troubleshooting
## <a name="library_file-not-found"></a>library file not found
During [compiling](#compiling-main-program)
and/or [[running main program|run-simulation]],

when error something like `... *.so, not found ...` appears

e.g. 
``` shell
... libmpi.so, not found ...
...
$QPROP_DEP_DIR/openmpi//lib/libmpi.so: undefined reference to `orte_state_base_framework'
collect2: error: ld returned 1 exit status
...
```

then, try setting `$LD_LIBRARY_PATH` as follows
``` shell
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$QPROP_DEP_DIR/openmpi/lib
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$QPROP_DEP_DIR/gsl/lib
```

and [compiling](#compiling-main-program) again.

[git-install-ref]: https://git-scm.com/download/linux