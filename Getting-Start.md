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
> echo "export STARPATH='~/starware'" >> ~/.bash_profile
> source ~/.bash_profile
```

Check the directory,
```bash
> echo $STARPATH
```

Make an alias to start the program directly,
```bash
> echo "alias star='$(STARPATH)/starware'" >> ~/.bash_profile
```

## Starting program
Start the program with the alias just you made.
```bash
> star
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