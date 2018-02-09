# Getting Start
After finish the installation, you can start the program now.

## Setting configuration
For your convenience, modify .bash_profile source code.
```bash
> echo "export STARPATH='your_starware_directory'" >> ~/.bash_profile
> source ~/.bash_profile
```

For example,
```bash
> echo "export STARPATH='~/STARWARE/starware'" >> ~/.bash_profile
> source ~/.bash_profile
```

Check the directory,
```bash
> echo $STARPATH
```

Make an alias to start the program directly,
```bash
> echo "alias star='${STARPATH}/starware'" >> ~/.bash_profile
```

## Starting program
Start the program with the alias just you made.
```bash
> star
```

The program starts and the interface shows like below:

<img src="image/1-1.png" alt="Drawing" style="width: 500px;"/>

## Loading a data file
Follow as shown below to load the data file:

<img src="image/1-2.png" alt="Drawing" style="width: 500px;"/>

Click Open function in File banner on the left-top.

<img src="image/1-3.png" alt="Drawing" style="width: 500px;"/>

Select the data file you want to analyze.

<img src="image/1-4.png" alt="Drawing" style="width: 500px;"/>

Set bin sizes for x and y.

<img src="image/1-5.png" alt="Drawing" style="width: 500px;"/>

Now you are ready to start.
