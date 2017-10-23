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

<img src="https://drive.google.com/file/d/0B7gZCIaBpN2LRXhmTVJObndDM00/view?usp=sharing" alt="Drawing" style="width: 500px;"/>

(The GUI interface may change for different distributed version.)

The embedded RINT window will keep showing the alerts, errors, results and etc.:

<img src="https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/2987/6656.png" alt="Drawing" style="width: 500px;"/>

## Loading a data file
Follow as shown below to load the data file:

<img src="https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/2987/6657.png" alt="Drawing" style="width: 500px;"/>

Click Open function in File banner on the left-top.

<img src="https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/2987/6658.png" alt="Drawing" style="width: 500px;"/>

Select the data file you want to analyze.

<img src="https://s3-ap-northeast-2.amazonaws.com/opentutorials-user-file/module/2987/6660.png" alt="Drawing" style="width: 500px;"/>

Now you are ready to start.

(The data is taken from the 152Eu and 133Ba sources.)