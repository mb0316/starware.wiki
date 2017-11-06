# Time gamma coincidence analysis

This chapter is dedicated for time correlated gamma-ray analysis function of STARWARE.

After you successfully load the *.mat data file with time-gamma coincidence matrix, you can begin the analysis.

## Time gated signles spectrum

1. open *.mat file with the time-gamma matrix.

<img src="image/3-1.png" alt="Drawing" style="width: 500px;"/>

2. set the time gate on the right side.

<img src="image/3-2.png" alt="Drawing" style="width: 50px;"/>

In this example, the condition is set by 0 to 500.

**`The axis for time must be set.`**

3. click "TIME GATE" button and move to the third tab named **`T. Gated Spectrum`**.

<img src="image/3-3.png" alt="Drawing" style="width: 500px;"/>

<img src="image/3-4.png" alt="Drawing" style="width: 500px;"/>

4. for time difference analysis, set the conditions on the right side in the present tab.

<img src="image/3-5.png" alt="Drawing" style="width: 50px;"/>

In this example, two spectra are set by 0 to 500 and 0 to 200, respectively.

5. click "TIME DIFF" button and check the result.

<img src="image/3-6.png" alt="Drawing" style="width: 500px;"/>

## Netarea analysis

1. to obtain the peak information such as the mean value, and netarea, you may choose two ways:
	one is using an efficiency calibration,
	the other is without using it.

In this example, the efficiency calibration is considered.

2. click "EFF. OPEN" button to call the efficiency calibration data file.
**`The efficiency calibration file is in the format of *.root. Using ROOT program, please save the TF1 fit result in ROOT file.`**

<img src="image/3-7.png" alt="Drawing" style="width: 500px;"/>

3. set the gate conditions such as the following figure.

<img src="image/3-9.png" alt="Drawing" style="width: 500px;"/>

**`For this analysis, please just define two gate conditions. No background information is required.`**

4. click the "NET AREA" button and check the result in the second tab.

<img src="image/3-10.png" alt="Drawing" style="width: 500px;"/>

This result was obtained from the timing gated singles spectrum.

In the following example, the netarea calculation by using the total singles spectrum will be introduced.

5. move to the first tab and set the gates on the second canvas.

<img src="image/3-11.png" alt="Drawing" style="width: 500px;"/>

6. click the "NET AREA" button in the first tab and check the result in the second tab.

<img src="image/3-12.png" alt="Drawing" style="width: 500px;"/>


