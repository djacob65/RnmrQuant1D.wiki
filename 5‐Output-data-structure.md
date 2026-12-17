## Organizations and structure of results

The production of results by _RnmrQuant1D_ are stored either in its instance (object) or on disk depending on the type of processing.

Below are the details of the lists resulting from the integration of two compounds ('_shikimate_','_tyrosol_') on the same zone (_28_) on a set of 3 repetitions of the same sample (_GLBBI_RB_AJdos-S10_AA1-38_)

<br>

### 1 - Computation of integrations only

This is done using the _[proc_Integrals()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-proc_integrals)_ function. There are two lists containing all the results stored directly in the instance.

<br>

**1.1 - Identification and integration data**

The '**_res_**'  list contains all results regarding integration data as well as information on compound identification.

```r
str(rq1d$res)
```

```
List of 6
 $ proctype   : chr "integration"
 $ allquantifs:'data.frame':	6 obs. of  7 variables:
 $ peaklist   : chr [1:6, 1:4] "GLBBI_RB_AJdos-S10_AA1-38" "GLBBI_RB_AJdos-S10_AA1-38" ...
 $ infos      :'data.frame':	3 obs. of  12 variables:
 $ zones      : num 28
 $ ncpu       : num 3
```

<br>

The '_allquantif_' dataframe contains all the data regarding the integrations. There is one row per compound and per sample (with possible repetitions). If we want to produce a Samples X Compounds matrix for integrations and SNRs, we must use the _[get_Matrix_Integrals()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-get_matrix_integrals)_ and _[get_Matrix_SNR()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-get_matrix_snr)_ functions respectively.


```
rq1d$res$allquantifs
```

![image](https://github.com/user-attachments/assets/c0ea0d4e-42f4-416a-b354-83b1c10e6d24)

<br>

The '_infos_' dataframe contains information about peak fitting and deconvolution quality. There is one row per sample and per zone.
```
rq1d$res$infos
```

![image](https://github.com/user-attachments/assets/066b0ea5-96e3-40b1-a781-d8f3f4265386)

<br>

The '_peaklist_' matrix contains the peak number list for each compound in each zone and for each sample. These numbers serve as an index into the peaklist table relative to each sample. See the section 1.2.

```
rq1d$res$peaklist
```

![image](https://github.com/user-attachments/assets/d0f39a6c-22b4-4393-89ff-aa68862d01bb)

<br>

**1.2 - Spectral and fitting data**

The **_specList_**' list contains all the spectral data as well as the fitting results. There are as many entries as there are samples, including any repetitions. Let's take a closer look at the entry for the first sample.

```r
str(rq1d$specList[[1]])
```

```
List of 15
 $ samplename: chr "GLBBI_RB_AJdos-S10_AA1-38"
 $ samplecode: chr "GLBBI_RB_AJdos-S10_AA1-38-2"
 $ sampleidx : num 1
 $ expno     : chr "2"
 $ path      : chr "C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/S10-AA1/GLBBI_RB_AJdos-S10_AA1-38/2"
 $ acq       :List of 21
 $ param     :List of 44
 $ proc      :List of 5
 $ fit       :List of 5
  ..$ Y       : num [1:65536] 269270 357100 475406 482657 588764 ...
  ..$ Ymodel  : num [1:65536] 0 0 0 0 0 0 0 0 0 0 ...
  ..$ peaks   :'data.frame':	19 obs. of  7 variables:
  ..$ infos   :'data.frame':	1 obs. of  11 variables:
  ..$ ppmrange: num [1:2] 6.78 6.86
 $ ppm       : num [1:65536] -3.19 -3.19 -3.19 -3.19 -3.19 ...
 $ int       : num [1:65536] 269270 357100 475406 482657 588764 ...
 $ size      : int 65536
 $ dppm      : num 0.000244
 $ pmin      : num -3.19
 $ pmax      : num 12.8
 $ Noise     : num 180930
 $ TSPwidth  : num 0.489
 - attr(*, "class")= chr "Spectrum"
```
The '_acq_', '_params_' and '_procs_' lists are dedicated to spectrum preprocessing using the _[Rnmr1D](https://github.com/INRA/Rnmr1D/)_ package. They contain respectively the acquisition parameters, the preprocessing parameters and the parameters resulting from the preprocessing.

The vectors '_ppm_' and '_int_' contain the chemical shift values ​​and their spectral intensities respectively.

The '_fit_' list contains the peak fitting data. It contains the original spectrum after preprocessing (_Y_) and the model spectrum resulting from deconvolution (_Ymodel_). It also contains two dataframes.


<br>

a - The list of peaks for all zones for the sample.

```
rq1d$specList[[1]]$fit$peaks
```

![image](https://github.com/user-attachments/assets/798fbfc8-3d85-4979-bd4e-c52ba083a59a)

<br>

b - Peak fitting information for each zone

```
rq1d$specList[[1]]$fit$infos
```

![image](https://github.com/user-attachments/assets/ad11a55a-e04d-4351-b20e-d468b159cf4c)

<br>

### 2 - Computation of quantification

This is done using the _[proc_Quantification()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-proc_quantification)_ function. The results are stored on disk in RData format. Therefore, they must be reloaded into memory before they can be used. As with integrations, two types of data are available.

<br>

**2.1 - Quantification data**

* Data must be reloaded into memory before they can be used help with the _[get_output_results()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-get_output_results)_ function.

```r
out <- rq1d$get_output_results()
str(out)
```

```
List of 10
 $ samples        :'data.frame':	3 obs. of  10 variables:
 $ fitinfos       :'data.frame':	3 obs. of  13 variables:
 $ quantif        :'data.frame':	3 obs. of  2 variables:
 $ SNR            :'data.frame':	3 obs. of  2 variables:
 $ Int            :'data.frame':	3 obs. of  2 variables:
 $ fP_Mat         : num [1:2, 1:5] 103047 100845 103603 102620 105242 ...
 $ stds           :'data.frame':	3 obs. of  7 variables:
 $ profil_quantif :'data.frame':	3 obs. of  8 variables:
 $ profil_fitting :'data.frame':	1 obs. of  9 variables:
 $ profil_compound:'data.frame':	2 obs. of  2 variables:
```

The returned list (named "out" here) contains several dataframes. Most of them can be saved, spread across several tabs, within a workbook in XLSX format using the _[save_Results()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-save_results)_ function.

* '_samples_' : sample tables with extensive metadata
* '_fitinfos_' : peak fitting information for each zone
* '_quantif_', '_Int_', '_SNR_' are the result matrices concerning the quantification, the integration and the SNR respectively.
* '_stds_' : contains information from the calibration profile (see _[QC-QS](https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS)_)
* '_profil_quantif_','_profil_fitting_', '_profil_compound_' : contains information from the different sections of the quantification profile (see _[Quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile)_)
* '_fP_Mat_' : PULCON factor tables for each quantification standard.

<br>

* Sample tables with extensive metadata
```
out$samples
```

![image](https://github.com/user-attachments/assets/b0e16f4f-5983-41f5-a896-e146fe0921ac)

<br>

* Peak fitting information for each zone
```
out$fitinfos
```

![image](https://github.com/user-attachments/assets/40dd15e1-5f88-49d6-a95e-3824d4ae0105)

<br>

* PULCON factor tables for each quantification standard.

```
out$fP_Mat
```

![image](https://github.com/user-attachments/assets/d3996694-0a38-466f-92f5-0b7812876950)


<br>

**2.2 - Spectral and fitting data**

* Data must be reloaded into memory before they can be used help with the _[get_spectra_data
()](https://github.com/djacob65/RnmrQuant1D/wiki/A0%E2%80%90Reference-Manual#method-get_spectra_data)_ function.

```r
rq1d$get_spectra_data()
```

spectral data is stored in the instance's _specList_ list, the structure of which is identical to that described in Section 1.2.

<br>

### 3 - Interdependence graph

**3.1 - between the main methods and the Rnmr1D package**

<img width="1332" height="476" alt="image" src="https://github.com/user-attachments/assets/ff2b4936-8ba7-41e0-b308-e9deb4719961" />

<br>

**3.2 - with more details for the core of the workflow**

<img width="1382" height="636" alt="image" src="https://github.com/user-attachments/assets/771413f8-4c12-41bf-b756-4f6704617fd3" />

<br><br>
