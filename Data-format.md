# Data Format
STARWARE supports matrix data file (*.mat) which is same as RADWARE data format.

## How to make matrix data file.
The matrix file has to be 4kX4k (4096 channels for each) matrix in binary.
For example, if the data is the short type interger, the data file size should be 32 MB.
One row for a based axis should have 4096 compoments.
The following C program example would be helpful for your work.
```bash
> fwrite(YOUR_DATA_POINTER, sizeof(short), 4096, YOUR_DATA_OUTFILE_POINTER);
```

or

```bash
> fwrite(YOUR_DATA_POINTER, sizeof(int), 4096, YOUR_DATA_OUTFILE_POINTER);
```

Of cource, YOUR_DATA_POINTER is a pointer of your data array container with 4096 short or int type integers, and YOUR_DATA_OUTPUTFILE_POINTER is a pointer of your matrix data file.

The C program command should be included in your code.

Good luck!
