# Installation
**`Before you start, ROOT and CMAKE programs should be installed in your local computer.`**

**`Strongly recommend to install ROOT6(6.08, 6.09, 6.10) and CMAKE3.8.`**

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
Make a build directory to compile and move to this directory:
```bash
> mkdir build
```
```bash
> cd build
```

Do cmake:
```bash
> cmake ..
```

Start compiling using makefile:
```bash
> make
```

The library file is now built and the installation is finished.