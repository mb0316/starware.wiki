# Data Format
STARWARE supports two types of data formats:
1. matrix data file (*.mat) which is same as RADWARE data format.
2. root data file (*.root) including a TH2 object.

## How to make matrix data file.
The matrix file has to be 4kX4k (4096 channels for each) matrix in binary.
For example, if the data is the short type interger, the data file size should be 32 MB.
One row for a based axis should have 4096 compoments.
The following C program example would be helpful for your work.
```C
fwrite(YOUR_DATA_POINTER, sizeof(short), 4096, YOUR_DATA_OUTFILE_POINTER);
```

or

```C
fwrite(YOUR_DATA_POINTER, sizeof(int), 4096, YOUR_DATA_OUTFILE_POINTER);
```

Of cource, YOUR_DATA_POINTER is a pointer of your data array container with 4096 short or int type integers, and YOUR_DATA_OUTPUTFILE_POINTER is a pointer of your matrix data file.

The C program command should be included in your code.

Good luck!

## How to make root data file.
Using ROOT program, please store your data in TH2D object.

An example is shown below:
```C
TH2D* mat = new TH2D("MAT_NAME", "", 4096, 0, 4096, 4096, 0, 4096);

////////////////////////////////////////////////
//Algorithm for building a matrix output file.//
///////////////////////////////////////////////

TFile* file = new TFile("YOUR_ROOT_OUTPUT_FILE_NAME", "RECREATE");
file->cd();
mat->Write();
file->Close();
```