# Getting Start
After finish the installation, you can start the program now.

## Setting configuration
For your convenience, config .bash_profile source code.
```bash
> echo "export STARPATH='your_starware_directory'" >> ~/.bash_profile
> source ~/.bash_profile
```

For example,
```bash
> echo "export STARPATH='~/starware/'" >> ~/.bash_profile
> source ~/.bash_profile
```

Check the directory,
```bash
> echo $STARPATH
```

Make an alias that move to the directory,
```bash
> echo "alias star='cd $(STARPATH)'" >> ~/.bash_profile
```

## Starting program
Redirect to the home directory of your STARWARE.
```bash
> star
```

Check the directory,
```bash
> ls
```

You may find two source files:

* starware.cpp : a source file to start the program.
* rootlogon.C : rootlogon source file. This file helps to load the external library file just you made. If you have any change regarding rootlogon in .rootrc, you should be careful and modifiy the .rootrc file before you start.

Type as follow:
```bash
> root starware.cpp
```

The program starts and the interface shows like below:



(The GUI interface may change for different distributed version.)

The embedded RINT window will keep showing the alerts, errors, results and etc.:

## Loading a data file
Follow as shown below to load the data file:



Click Open function in File banner on the left-top.



Select the data file you want to analyze.



Now you are ready to start.

(The data is taken from the 152Eu and 133Ba sources.)