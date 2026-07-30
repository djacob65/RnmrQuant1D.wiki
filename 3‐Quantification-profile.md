## Introduction 

The file called quantification profile allows us to configure all the steps of spectrum processing, namely from preprocessing to identification and integration, then to quantification of the targeted chemical compounds in the sample. This quantification profile is highly dependent on the following conditions :

   * Sample type (e.g. Red wine, White wine, …)
   * Sequence (ZGPR, NOESY)
   * NMR Field (400MHz, 500MHz, …)

To set the quantification profile, it is necessary to identify the peaks relative to the targeted chemical compounds and then to determine the corresponding zones of interest to be deconvoluted. In particular, from the NMR spectra of samples, compound-specific signals must be identified such that they do not completely overlap with other signals (see _Peak quantification_)

* Example of complete quantification profile with its 4 sections:

![image](https://github.com/user-attachments/assets/e64a6614-fa5a-4f00-abdc-042d2e428255)

Each profile defines the following processing sections :
   * '_**preprocess**_': the preprocessing step, namely the transformation of the _FID_ into the frequency domain (_ppm_)
   * '_**fitting**_' The spectrum is divided into zones of interest, then each zone is deconvolved.
   * '_**quantif**_': In each of the deconvolved zones of interest, we search for compounds based on shape and location specifications defined by patterns or rules.
   * '_**compound**_' : gives the molar mass (_MW_) for the targeted chemical compounds

The file must be in _TSV_ (Tab-Separated-Value) format. Lines starting with a _#_ are ignored. Therefore, for ease of reading, each section has a line starting with a _#_ to describe the columns.

<br>

## Spectra preprocessing 

The **preprocessing** step consists in transforming the _FID_ into the frequency domain (_ppm_). This step is important because it must produce perfectly phased spectra and this automatically, thus freeing itself from operator biases.

![image](https://github.com/user-attachments/assets/e92c92e3-68af-4955-84e6-ccca33f731af)

In order to improve the 0th order phasing, the average value around the _TMSP_ signal (1) must be as close as possible to zero (_MVPZTSP_ parameter). Similarly, the average value near zero (2) over a fixed width (_DHZPZRANGE_ parameter) must be as close as possible to zero.


<br>

* Example of '_**preprocess**_' section 

![image](https://github.com/user-attachments/assets/9e83b62c-599b-4caf-9b82-36c394e8bace)

This section is used to define the preprocessing of spectra. It must have only one line.

* The first column must contain the keyword '**_preprocess_**'.
* The **_LB_** parameter corresponds to the Line Broadening to be applied to the _FID_.
* The **_ZFFAC_** parameter corresponds to the Zero Filling. For example, 2 means that the length of the _FID_ is doubled by filling with zeros, and 4 indicates that the operation is repeated.
* The **_TSPPHC_** parameter concerns phasing. It is composed of two values ​​separated by a comma. The first value (_MVPZTSP_ parameter) indicates that the zero-order phasing will be improved by canceling the average value around the _TMSP_ signal. The second value  (_DHZPZRANGE_ parameter) allows to specify the width of the spectrum in Hz after the _TMSP_ signal that must have a zero average.
* The **_CALIBRATION_** parameter allows you to calibrate the spectrum. This means that all ppm values ​​in the rest of the profile will be referenced to the new scale.The setting is composed of four values separated by a comma. The first two correspond to the ppm range containing the peak(s) to be calibrated. The third value corresponds to the new ppm value, and the fourth value corresponds to the shape of the signal to be calibrated: 's' for a singlet, 'd' for a doublet. In the latter case, the central ppm value will be positioned at the ppm value indicated by the third value.
 
<br>

## Peak Fitting 

The **peak fitting** step consists of deconvolving zones of interest in order to obtain the model of each peak in the zone. The figure below shows the type of model chosen as well as its parameters:

![image](https://github.com/user-attachments/assets/fb4b221d-6ab8-4c12-b269-fdd40cf86b98)

The model chosen for the peaks is a pseudo-voigt which is a mixture by summation of a Lorentzian and a Gausian. A parameter allows us to fix the proportion of Lorentzian and therefore by complement to 1, that of the Gausian. Furthermore, the peaks in certain zones impacted by the sequences involving one or more presaturations, may not be symmetrical. This is why a parameter was introduced into the model to take into account a possible asymmetry of the peaks (A.L. Stancik, E.B. Brauns (2008) Vibrational Spectroscopy [doi:10.1016/j.vibspec.2008.02.009](https://doi.org/10.1016/j.vibspec.2008.02.009)).

<br>

The decomposition of the spectrum into a sum of model signals (<i>e.g.</i> pseudo-voigt) involves the recognition of the number and position of peaks. It why _Peak fitting_ is preceded by a **Peak picking** using two approaches. The first, based on the maxima method (A), consists of finding the maximum of each peak. The second, based on the minima method (B), consists of identifying the negative peaks of the second derivatives. For both methods, the peaks must meet certain constraints, as illustrated in the figure below. In practice, the maxima method is used first, and then the list of peaks is completed using the minima method.

<img width="982" height="593" alt="image" src="https://github.com/user-attachments/assets/f34900bf-7879-45b5-8340-0e95c7f49294" />

<br><br>

Before the _Peak picking_ step, the **spectra must be filtered to limit the effect of noise**. Nevertheless, the filtering must be gentle enough to preserve the shoulders of overlapping peaks, and efficient enough to eliminate white noise. [Wavelet](https://en.wikipedia.org/wiki/Wavelet) filtering ensures its conditions on spectra with a not too low Signal to Noise ratio. _RnmrQuant1D_ implements a filtering by [Daubechies wavelets](https://en.wikipedia.org/wiki/Daubechies_wavelet) (_filters=1_).
In cases where the signal-to-noise ratio is low, _RnmrQuant_ implements a [Savitzky-Golay](https://en.wikipedia.org/wiki/Savitzky%E2%80%93Golay_filter) filtering, which is very effective at eliminating noise, but unfortunately does not preserve the shoulders of overlapping peaks (_filters = 3_). This filtering will therefore be reserved for very noisy zones.

* Example of a noisy zone

![image](https://github.com/user-attachments/assets/f996df0b-3add-4095-841a-c31f9981712f)

-Peak picking_ preceded by wavelet filtering (_filters=1_) finds 3 peaks while peak picking preceded by Savitzky-Golay filtering (_filters=3_) finds only one as expected.

<br>

The _peak fitting_ is also preceded by a **baseline correction** (_qbl_ in the fitting parameters)

* Example of a baseline correction applied on the chosen zone of ​​interest (indicated by the double arrow in blue) - Each color represents 3 repetitions of dosed additions. 

![image](https://github.com/user-attachments/assets/a534f641-b38f-41e1-b402-12912fb941f2)

<br>

The **zones of interest** should be chosen as small as possible but ensuring that each end of the zone corresponds to the baseline, _i.e._ does not intersect a peak. Indeed a baseline correction will be performed on this zone considering that the ends belong to the baseline.

* Example of deconvolved zone of ​​interest.

![image](https://github.com/user-attachments/assets/7cc87312-706b-40f5-9f37-850b26156611)

The model spectrum (_blue_) here completely overlaps the original spectrum (_orange_). The residual signal is in _pink_.

<br>

* Example of '_**fitting**_' section 

![image](https://github.com/user-attachments/assets/5b3cf31d-f5e6-4376-bc99-f94587cc0f1c)

This section is used to define the different areas to deconvolve. It can have several lines, and each line has 9 columns.

* The first column must contain the keyword '**_fitting_**'.
* The **_PPM1_** and **_PPM2_** parameters define the boundaries of the zone to deconvolve.
* The **_obl_** parameter is used to set the order of the  polynome of the baseline to include in the model to optimize. A value equal to 0 means that there is no baseline to add. This parameter is used for zones to deconvolve at the foot of large peaks. In this case, an order between 6 and 12 is set.
* The **_qbl_** parameter (0 or 1) indicates that a baseline processing will be performed before deconvolution. This type of processing is very effective on small zones and when both ends must be close to zero.
* The **_asym_** parameter is used to set the maximum value of the asymmetry of the peaks. See above.
* The **_etamin_** parameter allows to set the minimal Lorentzian proportion in the pseudo-voigt function. See above.
* The **_filters_** parameter indicates what type of filters will be applied to the spectra before peak picking. See above.
* The **_addpeaks_** parameter indicates whether additional peaks should be added to fill "holes", i.e. typically highly overlapping peaks.
* The **_zone_** parameter must correspond to a quantification zone. See below.

<br>

## Peak Quantification

Once the zone of ​​interest has been deconvoluted, it is possible to search the list of peaks in this zone for the targeted chemical compound(s).

<b>Warning</b>: It would be tempting to hypothesize that each resonance resulting from the deconvolution corresponds exactly to the partial or total signature of one of the compounds included in the mixture. But we know that this is not entirely true. Indeed, it must be kept in mind that the adjustment process seeks to mathematically optimize the sum of the peaks to make it match the spectrum as perfectly as possible, without any guarantee that the peaks correspond to a physical reality. 

<b>Advice</b>: The chosen resonances (_i.e._ the peaks) resulting from deconvolution on which we will rely to identify and then quantify a targeted compound of interest must not be completely overlapped with another resonance that does not belong to the spectral signature of the targeted compound. However, in case of peak overlap, those belonging to the targeted compound must be significantly more intense to be able to better discriminate and quantify them precisely. Furthermore, the peaks of the targeted compounds must not be too low in intensity at the foot of a large peak to be able to be deconvoluted accurately. Similarly, they must respect an intensity level compatible with their quantification (LOQ).

* Example of zone of ​​interest with targeted chemical compounds identified

![image](https://github.com/user-attachments/assets/8e9432fd-6cfe-44f1-a738-ca11c5b613c3)

We see that galacturonic acid is clearly identified and will therefore be quantified accurately. Xylose represents a borderline case here, as the intensity of its peaks is barely higher than that of neighboring peaks. The case of alpha-glucose is intermediate: even if correctly identified, we cannot guarantee that it will be quantified with great precision (_i.e._ <5%). Nevertheless, its quantification will be significantly better than with a bucketing approach.

<br>

To carry out this search, we first rely on the location of the targeted compound, then either on the shape (pattern) or on a rule allowing us to discriminate the peak(s) among others.

<br>

* **Pattern / Rules for Peak assignments**

The table below describes the _patterns_ and _rules_, specifying the parameters _P1_, _P2_ and _P3_ for each. Some parameters can have multiple values ​​separated by commas. In column P3, the parameters between brackets <> are optional.

Pattern/Rule | Description | P1 | P2 | P3 
--- | --- | --- | --- |---
b | Find 'nbpeaks' peaks in the ppm range ppm1,ppm2. nbpeaks=0 means all peaks. The optional parameter 'ratioPN' (5 as the default) specifies a limit for peak intensities given as peak-to-noise ratio. | ppm1 | ppm2 | nbpeaks,\<ratioPN\>
s | Find a singulet with the central value at ppm0 within the dppm tolerance,  at the specified rank | ppm0 | dppm | rank
d | Find a doublet with the central value at ppm0 and J as the coupling value based on the specified criterion. The optional parameter 'ratio' (1.4 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
t | Find a triplet with the central value at ppm0 and J as the coupling value based on the specified criterion. The optional parameter 'ratio' (1.3 as the default) specifies a limit for the ratio of the intensities of the two side peaks. The optional parameter 'dJ' (0.35 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
q | Find a quadruplet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (3 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
m | Find a quintet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (1.1 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value. | ppm0 | J | criterion,\<ratio\>,\<dJ\>
m2 | Find a septet with the central value at ppm0 and J as the coupling value. The optional parameter 'ratio' (1.1 as the default) specifies a limit for the ratio of peak intensities. The optional parameter 'dJ' (0.3 as the default) specifies a tolerance limit for the coupling value.  | ppm0 | J | criterion,\<ratio\>,\<dJ\>
dd | Find a doublet of doublet with the central value at ppm0 and J1,J2 as coupling values based on the specified criterion. The optional parameter 'ratio' (2.2 as the default) specifies the limit of the ratio of peak intensities. | ppm0 | J1,J2 | criterion,\<ratio\> 
Rule r1 | Among the peaks having a S/N greater than 'ratioPN' (25 as the default), take the nth peak (rank>0) in increasing ppm order, otherwise (rank<0) in decreasing ppm order | ppm1 | ppm2 | rank,\<ratioPN\>
Rule r2 | Among the peaks having a S/N greater than 'ratioPN' (25 as the default), take the first peak which is distant at least Jmin Hz but not more than Jmax Hz from the first peak of the selected ppm interval. If Jmin is positive, consider the first peak from the smallest ppm, otherwise from the largest ppm. Jmax will have automatically the same sign that Jmin | ppm1 | ppm2 | Jmin,Jmax,\<ratioPN\>
Rule r3 | Among doublets that have a ratio between intensities lower or equal to ratio, take one which has the greatest intensity | ppm0 | J | ratio 
Rule r4 | Find the doublet based on the ppm0 and J parameters , then also take the two peaks of greatest intensities located between the two peaks of the doublet | ppm0 | J | dJ
Rule r5 | Find the doublet according to the parameters ppm0 and J but with the central value ppm0 located in the interval [ppm1, ppm2]. Take the doublet with the highest intensity. The optional parameters 'criterion', 'ratio', and 'dJ' play the same roles as those described above.  | ppm0 | J | ppm1,ppm2,\<criterion\>,\<ratio\>,\<dJ\>
Rule r6 | Find a multiplet having N peaks (nbpeaks) separated by at most D Hz and at least 1 Hz. Peaks must be contiguous. | ppm1 | ppm2 | nbpeaks,D
Rule r7 | Take the highest intensity peak in the selected zone. Then if some peaks are close to the first one in intensity (ratio<2) and in distance (D Hz) then also take these peaks. | ppm1 | ppm2 | ratio,D
Rule r8 | find 'nbpeaks' consecutive peaks having a coupling value equal to 'J' in the ppm range (e.g shikimic acid). The optional parameter 'snrthres' specifies the peak-to-noise ratio (5 as the default) below which peaks are ignored.   | ppm1 | ppm2 | J,nbpeaks,\<snrthres\>

Note: The _criterion_ value for patterns _d_, _t_, _q_, _m_, _m2_, _dd_, and _r5_,  must be between 0 and 3, as defined below.
* _criterion = 0_ : takes into account the difference in ppm AND the difference in the coupling value
* _criterion = 1_ : same as criterion 0 AND the difference in the peak intensity ratio
* _criterion = 2_ : takes into account the difference in the coupling value AND the difference in the peak intensity ratio
* _criterion = 3_ : takes into account the difference in ppm only

<br>

* Example of '_**quantif**_' section 

![image](https://github.com/user-attachments/assets/b95a4fca-277f-4e76-99d0-29ec138c342d)

This section is used to define the different compounds to be identified for integration followed by quantification. It can have several lines, and each line has 9 columns. A compound can be defined on several lines, and several compounds can be on the same zone.

* The first column must contain the keyword '**_quantif_**'.
* The second column must contain the name of the compound. This name must also be present in the '**_compound_**' section. See below.
* The **_Pattern_**, **_P1_**, **_P2_** and **_P3_** parameters are used to define the methods for identifying the compound on the zone. See the table of patterns and rules above.
* The **_calibration_** parameter allows you to calibrate the spectrum before applying the rule or searching the pattern. Its format is the same as for the preprocessing section. Equal to zero if no calibration.
* The **_SNRMIN_** parameter specifies the minimum signal-to-noise ratio for the compound to be quantified.
* The **_NP_** parameter defines the number of protons corresponding to the identified pattern of the compound.
* The **_CF_** parameter is used to apply a correction factor to the integral of the peaks included in the pattern.
* The **_zone_** parameter must correspond to a deconvolution zone. See above.
<br>

* Example of '_**compound**_' section 

![image](https://github.com/user-attachments/assets/4765913c-c72c-439c-baa5-b51152c27185)

This section gives the molar mass (MW) of the targeted chemical compounds. It has one row per compound.

* The first column must contain the keyword '**_compound_**'.
* The second column must contain the name of the compound.
* The **_MW_** parameter gives the molar mass.

<br>

## Additional information

In the [profile-check](https://github.com/djacob65/RnmrQuant1D/wiki/4%E2%80%90profile%E2%80%90check) page, we show how to only perform a quantification profile check by integrating the patterns and visualizing them.

In the [Complementary tool](https://github.com/djacob65/RnmrQuant1D/wiki/6%E2%80%90Complementary-tool) page we show, using the _NMRProcFlow_ tool, how we can more easily find/verify the right models or rules to identify a targeted compound of interest.

<br>
