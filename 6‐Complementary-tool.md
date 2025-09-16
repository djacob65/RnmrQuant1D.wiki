## NMRProcFlow as a tool to facilitate the construction of the quantification profile

With the help of the [NMRProcFlow](https://nmrprocflow.org/) tool, we can more easily find/check the right patterns or rules to identify a targeted compound of interest, and determine the corresponding zone of ​​interest to deconvolve.

<br>

### Find the quantification zones


* **The spectra used as an example**

The set of spectra that serve as an example concerns 50 wine samples with 3 repetitions each, or 150 spectra acquired using a _noesy sequence_ with presaturation on water and ethanol, on a _Bruker 500MHz Advance III_ NMR spectrometer. Depending on the samples, measured compounds were added according to 4 concentration levels.

After loading the spectra into NMRProcFlow, we zoom in on the area corresponding to the compounds '**valine**' and '**isoleucine**'. The pattern we are interested in here is the valine doublet.

![image](https://github.com/user-attachments/assets/e09d11e8-13cc-4505-8c3d-0e1ddac0784b)

To identify and then quantify valine via RnmrQuant1D, a doublet (**_d_**) can be specified as a pattern by specifying the central PPM value  (**_ppm0_**) and the coupling value (**_J_**). But what we propose to do here is to first calibrate the spectra on one of the peaks, then specify the areas corresponding to the peaks taken separately.

<br>

* **1 - PPM calibration**

To align the maximum intensity of a singulet (_s_) in a ppm zone (_pzone1, pzone2_) to the _p0_ value, we calibrate all the spectra. The calibration ppm value is of course be _p0_.
In our case, we calibrate on the peak that is not overlapped by others compounds. We select with the mouse the zone including the same peak present on all the spectra then copy-paste the selected values ​​in the corresponding box of the form (see '[Interactive data processing](https://nmrprocflow.org/c3)' on how to process). We then put in the _p0_ value in the corresponding box. Finally we launch the alignment.

![image](https://github.com/user-attachments/assets/d28013d8-8f65-4a8f-9232-060b2919b565)

<br>

If the alignment seems correct, then we have our parameters to put in '_calibration_' column, namely pzone1, pzone2, p0 and 's'. Here the values ​​are '_0.985,0.992,0.989,s_'.

![image](https://github.com/user-attachments/assets/d8694291-9db6-41fc-85bd-7d5d0aeb6579)

Note: In case the alignment is not perfect, probably because the selected zone was not the right one, then you have to go back (Undo) and either readjust the zone or change the zone for the calibration.

<br>

* **2 - PPM zone selection**

We have two zone to select corresponding to the 2 peaks of the doublet. For each peak, we select the zone that frames it and only, avoiding selecting other peaks very close. NMRProcFlow gives the ppm values ​​when selecting with the mouse (red box). We can thus note the values ​​and report them in the quantification profile. We thus have a line for each peak.

![image](https://github.com/user-attachments/assets/170fd8d4-f3aa-43e2-8946-d1d66012e7c8)

This is how _NMRProcFlow_ can help you build the quantification profile.

<br>

### Test the baseline correction 

Finally, let's illustrate how we can test the baseline processing. We first choose the zone to be processed and then we proceed to the baseline correction using the '**_q-NMR_**' type which is the type of correction used by _RnmrQuant1D_ (_qbl_ parameter in the _fitting_ section). 

![image](https://github.com/user-attachments/assets/8d6110c2-79db-4625-bbfe-009bec77de8c)

<br>

![image](https://github.com/user-attachments/assets/31aa24da-d461-431c-b771-6b566c583b87)

If the correction is good then we can keep the ppm limits to put them in the '_fitting_' section (_PPM1,PPM2_ columns).

<br>
<hr>

<br>

**References**

* Jacob, D., Deborde, C., Lefebvre, M., Maucourt, M. and Moing, A. (2017) NMRProcFlow: A graphical and interactive tool dedicated to 1D spectra processing for NMR-based metabolomics, Metabolomics 13:36. [doi:10.1007/s11306-017-1178-y](http://link.springer.com/article/10.1007%2Fs11306-017-1178-y)

<br>
