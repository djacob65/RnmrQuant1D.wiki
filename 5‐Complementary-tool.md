## NMRProcFlow as a tool to facilitate the construction of the quantification profile

With the help of the [NMRProcFlow](https://nmrprocflow.org/) tool, we can more easily find/check the right patterns or rules to identify a targeted compound of interest, and determine the corresponding zone of ​​interest to deconvolve.

<br>

### Find the quantification zones


* **The spectra used as an example**

The set of spectra that serve as an example concerns 50 wine samples with 3 repetitions each, or 150 spectra acquired using a _noesy sequence_ with presaturation on water and ethanol, on a _Bruker 500MHz Advance III_ NMR spectrometer. Depending on the samples, measured compounds were added according to 4 concentration levels.


After loading the spectra into _NMRProcFlow_, we zoom in on the zone corresponding to the compound '**_myo-inositol_**'. The pattern we are interested in is a triplet.

![image](https://github.com/user-attachments/assets/9bda395b-2211-492d-9e28-3fe00e681ed5)

To select the triplet via _RnmrQuant1D_, we could have used the dedicated pattern, namely '**_t_**' for which we specify the central PPM value (**_ppm0_**) as well as the coupling value (**_J_**). But as we can see on the spectra, there are shifts between the different samples, but especially the triplet is covered by other compounds. So here, we rather choose the rule '**_r9_**' which does the following tasks:

    * first, align the maximum intensity in a ppm zone (pzone1,pzone2) to the p0 value,
    * then take all the peaks in the selected ppm range (ppm1,ppm2)

<br>

* **1 - PPM calibration**

To align the maximum intensity in a ppm zone (_pzone1, pzone2_) to the _p0_ value, we calibrate all the spectra. The calibration ppm value is of course be _p0_.
In our case, we calibrate on the peak that is not overlapped by others compounds. We select with the mouse the zone including the same peak present on all the spectra then copy-paste the selected values ​​in the corresponding box of the form (see '[Interactive data processing](https://nmrprocflow.org/c3)' on how to process). We then put in the _p0_ value in the corresponding box. Finally we launch the alignment.


![image](https://github.com/user-attachments/assets/482fc102-5ceb-4aa7-92f2-620d2dc9c3a6)

<br>

If the alignment seems correct, then we have our parameters to put in _P3_ column, namely _pzone1_, _pzone2_ and _p0_. Here the values ​​are _3.272, 3.282_ and _3.278_.

![image](https://github.com/user-attachments/assets/82028b67-eeae-4e3d-8877-24a270a3be9c)

Note: In case the alignment is not perfect, probably because the selected zone was not the right one, then you have to go back (Undo) and either readjust the zone or change the zone for the calibration.

<br>

* **2 - PPM zone selection**

We have three zone to select corresponding to the 3 peaks of the triplet. For each peak, we select the zone that frames it and only, avoiding selecting other peaks very close. _NMRProcFlow_ gives the ppm values ​​when selecting with the mouse (red box). We can thus note the values ​​and report them in the quantification profile. We thus have a line for each peak.

![image](https://github.com/user-attachments/assets/17f0fb3e-e967-4a7e-ade8-514956c24b88)

This is how _NMRProcFlow_ can help you build the quantification profile.

<br>

### Test the baseline correction 

Finally, let's illustrate how we can test the baseline processing. We first choose the zone to be processed and then we proceed to the baseline correction using the '**_q-NMR_**' type which is the type of correction used by _RnmrQuant1D_ (_qbl_ parameter in the _fitting_ section). 

![image](https://github.com/user-attachments/assets/f62082b7-0f91-4281-952e-f8534e4d3506)

<br>

![image](https://github.com/user-attachments/assets/4d2e949b-70c2-424d-8f52-13d190f123a7)

If the correction is good then we can keep the ppm limits to put them in the '_fitting_' section (_PPM1,PPM2_ columns).

<br>
<hr>

<br>

**References**

* Jacob, D., Deborde, C., Lefebvre, M., Maucourt, M. and Moing, A. (2017) NMRProcFlow: A graphical and interactive tool dedicated to 1D spectra processing for NMR-based metabolomics, Metabolomics 13:36. [doi:10.1007/s11306-017-1178-y](http://link.springer.com/article/10.1007%2Fs11306-017-1178-y)

<hr>

![image](https://github.com/user-attachments/assets/688b053a-7609-4d90-93cf-9d86e72b5199)