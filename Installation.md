# Installation
**`Before you start, ROOT and CMAKE programs should be installed in your local computer.`**

**`Strongly recommend to install ROOT6(v6.06, v6.08, v6.09, v6.10 and above) and CMAKE3.8.`**

**`This program also supports ROOT v5.34 but warning messages will appear during the installation.`**

## How to get source file.

First, one can get this program through https://github.com/mb0316/starware .

If you are using GitHub, follow the procedure below.

(only when using GitHub) Make a directory for the installation such as:
```bash
> mkdir ~/STARWARE
```

(only when using GitHub) Move to the directory and clone source files:
```bash
> cd ~/STARWARE
```
```bash
> git clone https://github.com/mb0316/starware.git
```
## Building STARWARE program
**`Before you start, please source thisroot.sh for indicating which ROOT will be used.`**

Move to the sub-directory and start installation with installation.sh:
```bash
> ./installation.sh
```

It will automatically build cmakefiles and makefiles.

Check the directory for the completion of the installation:
```bash
> ls
```

There will be "starware" executable file in the top directory.
