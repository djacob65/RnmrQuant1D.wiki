![image](https://github.com/user-attachments/assets/7d63db13-80d1-4a22-9a3c-7da00aaa5345)

**Package dedicated to quantification from 1D NMR spectra, including peak fitting and calibration using standard spectra.**

This package was initially developed as part of an [ANR project on wine authenticity](https://anr.fr/Project-ANR-21-CE21-0014). However, it is generic enough to be used on other biological and/or food matrices. This involves the implementation of an analytical protocol allowing quantification from an external standard (see references).

<br>

## Workflow for the automatic quantification

The figure below shows the complete workflow for automatic quantification of compounds implemented in the RnmrQuant1D package. 

![image](https://github.com/user-attachments/assets/964db6a2-1c56-4796-a70d-2a66bc0728e4)

The approach is based on
* an internal peak peaking followed by a deconvolution, also called peak fitting.
* an identification of the zones for each compound using a quantification profile, grouping all the parameters in the same file.
* a calibration using external standards.

<br>

## Data preparation

* Let's assume we have our data organized as shown in the figure below. This organization is presented here just as an illustration in order to separate the different data. But nothing prevents having a completely different organization. What is important is just to know where this or that data is stored.

<table style="border: none;"><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/b7be4f21-cbac-40b6-8083-925b4580c332"/>
</td>
<td>
<ul>
<li><b>Spectra</b>: set of spectra concerning the samples. There may be for the same sample several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>QC-QS</b>: QC-QS: set of spectra concerning quality control (QC) and quantification standards (QS). Similarly, there may be several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>Metadata</b>: Files describing the spectral data, namely the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/1%E2%80%90Samples" target="_about">samples</a> and the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS" target="_about">QC-QS</a>. Both of these files are in TSV (tab separated values) format.</li>
<li><b>Profiles</b>: Files containing the parameters for deconvolution and quantification, zone by zone. These files will be called <a href="https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90quantification-profile" target="_about">"quantification profile"</a> hereinafter.</li>
</ul>
</td></tr></table>

* Let's assume we have the output directories for logs and results files organized as shown in the figure below:
<table border=0><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/f532a22c-f92e-4c86-ad84-e03ef30eb7f2"/>
</td>
<td>
<ul>
<li><b>log</b>: Directory used to store all the log files corresponding to the processing of the samples. There is one log file per sample and they are all in plain text format (.txt)</li>
<li><b>RData</b>: Directory used to store the results of deconvolution and quantification for each sample. In addition to the RData files linked to the results (one file per sample), an additional RData file is used to store the context of the object used to generate the results. By storing the results in this way, it is possible to exploit them later in a new session. In order to properly separate the results for each sequence (e.g. zgpr, noesy) it is strongly recommended to create a subdirectory for each of the sequences.</li>
</ul>
</td></tr></table>

<br>

## Usage

### Initialization

* From the data organization shown above, we can initialize a whole set of variables each corresponding to either a directory, a file name, or a context information. It is also necessary to read the metadata files ([samples](https://github.com/djacob65/RnmrQuant1D/wiki/1%E2%80%90Samples) and [QC-QS](https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS)) and the [quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile).

```r
# Path
SPECTRADIR  <- '/data/Spectra'
QSDIR       <- '/data/QC-QS'
PROFILEDIR  <- '/data/Profiles'
METADATADIR <- '/data/Metadata'
OUTDIR      <- '/tmp'

# Types of Instrument/Sequence/Wine
Field <- '500'
Sequence <- 'noesy';
Type <- 'Red'

# The profile file - in the form of profile-<Type>-<Sequence>-<Field>.txt
PROFILE_FILENAME <- paste0(paste(c('profile-AJdos',Type,Sequence,Field),collapse='-'),'.txt')
PROFILE <- file.path(PROFILEDIR, PROFILE_FILENAME)

# Read the calibration profile
STDS_FILENAME <- 'standards-QC-QS.txt'
STDS_FILE <- file.path(PROFILEDIR,STDS_FILENAME)
stds_profil <- data.frame(read.table(STDS_FILE, header=T, sep="\t", dec=".", stringsAsFactors=F))

# Read the sample file
# Must contain at least 3 columns, namely Spectrum, Samplecode and F_dilution
SAMPLE_FILENAME <- 'samples.txt'
SAMPLEFILE  <- file.path(METADATADIR, SAMPLE_FILENAME)
samples <- utils::read.table(SAMPLEFILE, sep="\t", header=T,stringsAsFactors=FALSE)

# Output Directories
LOGDIR   <- file.path(OUTDIR,'log');      if (! dir.exists(LOGDIR) )    dir.create(LOGDIR, showWarnings = FALSE)
RDATADIR <- file.path(OUTDIR,'RData'); 	  if (! dir.exists(RDATADIR) )  dir.create(RDATADIR, showWarnings = FALSE)
RDATADIR <- file.path(RDATADIR,Sequence); if (! dir.exists(RDATADIR) )  dir.create(RDATADIR, showWarnings = FALSE)

# Full path of the results file
XLSOUTPUT_FILENAME <- paste0('Output_',Type,'_',Sequence,'_Results.xlsx')
XLSOUTPUT <- file.path(METADATADIR,XLSOUTPUT_FILENAME)
```

<br>

### Create and populate a new instance

* From the previously initialized variables, we should create a new instance of the RnmrQuant1D object and populate it with these variables.

```r
library(RnmrQuant1D)

# New instance
rq1d <- RnmrQuant1D$new()

# Populate the instance

# Paths
rq1d$RAWDIR <- SPECTRADIR
rq1d$QSDIR <- QSDIR
rq1d$TMPDIR <- LOGDIR
rq1d$RDATADIR <- RDATADIR

# Metadata / Profiles Files
rq1d$profil <- rq1d$readProfile(PROFILE)
rq1d$stds_profil <- stds_profil
rq1d$samples <- samples

# Contexte
rq1d$sequence <- Sequence
rq1d$Field <- Field
rq1d$Type <- Type
```
<br>

### Data checking

* We need to check with the 'check_all' method (with verbose set to TRUE) if all the data mentioned in the instance are correct and consistent.

```r
# Check if data is OK
rq1d$check_all(verbose=TRUE)
```
```
OK: /data/Spectra contains some Bruker spectra acquired with a noesy sequence
OK: all spectra reported in the sample table appear to match a spectrum under /data/Spectra
OK: the sample table has at least 3 columns with one named 'F_dilution'
OK: /data/QC-QS contains some Bruker spectra acquired with a noesy sequence
OK: the standard profile format seems correct
OK: the quantification profile format seems correct
OK: output directories are correctly defined
Success: 0 errors,  0 warnings
```

<br>

### QC-QS checking

* To be able to achieve insights into the quantitative composition of samples,  we will proceed to calculate the [PULCON](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/) correction factor for samples of both quantification standards (QS) and quality controls (QC). See [QC-QS](https://github.com/djacob65/RnmrQuant1D/wiki/QC%E2%80%90QS).

```r
# Sub-directories of the Quantification Standards (QS)
QSname <- 'GLBBI_RB_AJdos-S1_QR20'
QS <- rq1d$get_response_factors(rq1d$QStype, QSname, sequences=c('noesy'), thresfP=6, verbose=1)
QS$fPUL$noesy
```
```
$mean     110277.205683333
$CV       0.94
```

```r
# Sub-directories of the Qualite Control (QC)
QCname <- 'GLBBI_RB_AJdos-S1_QC20'
QC <- rq1d$get_response_factors(rq1d$QCtype, QCname, sequences=c('noesy'), thresfP=6, verbose=1)
QC$fPUL$noesy
```
```
$mean     110165.096425
$CV       <NA>
```

<br>

* Compliant with the international standard [ISO 17025](https://en.wikipedia.org/wiki/ISO/IEC_17025) which demands the check and confirmation of a standard-based quantification by an independently prepared control solution, we now c**heck that the QC concentration can actually be estimated with a good precision**.

```r
QC_tab <- rq1d$get_QC_estimation(QC, QS, 'noesy')
rq1d$displayTable(QC_tab, nbdec=3)
```

![image](https://github.com/user-attachments/assets/e7e2fa13-a128-4453-8a70-b68f4f96cdfa)
![image](https://github.com/user-attachments/assets/67d54845-435c-4056-90b7-e13d4a9c354a)

<br>

* We can **plot the regression result** for the QC concentration estimation

```r
fig <- rq1d$plot_QC_estimation(QC_tab, 'noesy')
rq1d$displayWidget(fig, width='auto')
```

![image](https://github.com/user-attachments/assets/8f326f09-1bd2-457a-8ca1-6ca58aeeefe4)


<br>

### NMR Quantification

* Analyte concentrations are calculated from the intensities (integrals) of their characteristic resonances using the [PULCON method](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/) (Pulse Length Based Concentration Determination). So we first need to **calculate the PULCON factor**.

```r
# Compute the calibration factor based on the standards for Quantification (QS)
rq1d$proc_fPULCON(QSname, thresfP=6, verbose=1)
```
```
Compute the PULCON factor ...
fP = 110277 ,  CV = 0.94 
elapsed time = 2.95 
```

<br>

* Then we can proceed to **calculate all or part of the targeted compound concentration** in the samples relying on the [quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile).

```r
# Compute the quantification for each sample
ncpu <- 6
cmpdlist <- c('acetoin', 'choline', 'fumaric acid','maleic acid')
zones <- NULL
reset <- TRUE

# Perform quantification processing - all results will be stored on disk (RData files)
rq1d$proc_Quantification(cmpdlist, zones, ncpu, reset, verbose=1)
```
```
Do quantification ... 
  1 out of  10 - GLBBI_RB_AJdos-S1_AA5-1 expno =  2 ...OK - duration = 4.50, remaining time =   40 sec 
  2 out of  10 - GLBBI_RB_AJdos-S1_AA5-1 expno =  4 ...OK - duration = 4.80, remaining time =   37 sec    
  3 out of  10 - GLBBI_RB_AJdos-S1_AA5-2 expno =  2 ...OK - duration = 3.84, remaining time =   31 sec    
  4 out of  10 - GLBBI_RB_AJdos-S1_AA5-2 expno =  4 ...OK - duration = 5.22, remaining time =   28 sec    
  5 out of  10 - GLBBI_RB_AJdos-S1_AA5-3 expno =  2 ...OK - duration = 4.83, remaining time =   23 sec    
  6 out of  10 - GLBBI_RB_AJdos-S1_AA5-3 expno =  4 ...OK - duration = 4.90, remaining time =   19 sec    
  7 out of  10 - GLBBI_RB_AJdos-S1_AA5-4 expno =  2 ...OK - duration = 5.29, remaining time =   14 sec    
  8 out of  10 - GLBBI_RB_AJdos-S1_AA5-4 expno =  4 ...OK - duration = 3.87, remaining time =    9 sec    
  9 out of  10 - GLBBI_RB_AJdos-S1_AA5-5 expno =  2 ...OK - duration = 4.24, remaining time =    5 sec    
 10 out of  10 - GLBBI_RB_AJdos-S1_AA5-5 expno =  4 ...OK - duration = 4.05, remaining time =    0 sec    
```
<br>

* We now **save all results into a workbook** (XLSX file) and also the whole context of the RnmrQuant1D instance into a RData file.

```r
# Save all results as a Workbook file (XLSX format)
filelist <- list(SAMPLEFILE=SAMPLEFILE, PROFILE=PROFILE, STDS_FILE=STDS_FILE)
rq1d$save_Results(XLSOUTPUT, filelist)

# Save the RnmrQuant1D instance (rq1d object) into a Rdata file
save(rq1d, file=file.path(RDATADIR,"RQ1D.RData"))
```
```
Results saved into /data/Metadata/500_AD-S1-Red_noesy_Results.xlsx 
Save the RnmrQuant1D instance (rq1d object) into /tmp/RData/noesy/RQ1D.RData 
```

<br>

* **Logs files and RData** are stored under the TMPDIR (/tmp) as shown below:

![image](https://github.com/user-attachments/assets/664514e1-2da7-4c49-b7ad-4458d9ece553)
![image](https://github.com/user-attachments/assets/24ad8be4-85ae-45f3-b9b7-b7000c387224)

<br>

* **Results file in XLSX format** generated automatically with several tabs

![image](https://github.com/user-attachments/assets/ddc6ce6c-6521-4662-8b02-2cc37ebe8063)

1. The table of samples with several information including the width at half-height of the TMSP
2. The table of integrations Samples X Compounds 
3. The table of SNR Samples X Compounds
4. The table of Quantification Samples X Compounds
5. The calibration profile
6. The quantification profile
7. Context information

<br>

* We can also **check the deconvolution quality** of a particular zone
   * R2 is R-square value of the fit
   * Int. Diff % is the integration difference in percent between the sample spectrum and the model spectrum for the same zone.  

```r
out <- rq1d$get_output_results()
rq1d$displayTable(out$fitinfos[out$fitinfos$zone==1, ], nbdec=3)
```

![image](https://github.com/user-attachments/assets/88d38fff-5827-4aad-9d19-8b8c098bc8ca)

<br>

### Spectra visualization

* Because all spectra, results & metadata are stored on disk, it is possible to view annotated spectra in a new R session.

```r
library(RnmrQuant1D)

RDATADIR <- 'tmp/RData';
load(file.path(RDATADIR,"RQ1D.RData"))

# Display samples table
rq1d$displayTable(rq1d$samples, nbdec=4)
```

![image](https://github.com/user-attachments/assets/89c83509-7d2a-4e58-8e1e-b313f0b0af03)

```r
# Show compound list
cmpdlist <- rq1d$quantpars$cmpdlist
cat("\ncompound list =",paste(cmpdlist, collapse=", "),"\n\n")
```
```
compound list = acetoin, choline, fumaric acid, maleic acid 
```

<br>

* Suppose we want to visually check the deconvolution for some quantifications. In the table of integrations shown below, we have framed two cells in red color, corresponding respectively to the compound 'actoin' for spectrum 3, and 'fumaric acid' for spectrum 4.

![image](https://github.com/user-attachments/assets/4239d810-d194-4ecc-9e27-71a4f82cfd2b)

<br>

* We must first **retrieve into memory all the spectral data** stored on disk (see above).

```r
# Get all spectra data into memory
rq1d$get_spectra_data()
```

<br>

* Visualization of the **compound 'actoin' for spectrum 3**

```r
# Display the  fit zone corresponding to the compound 'acetoin' for the spectrum 3
rq1d$plot_spectra(3, 'acetoin', plotmodel=TRUE, plotTrueSpec=FALSE, plotzones=FALSE, 
                  tags='id', legendhoriz=TRUE, verbose=TRUE)
```

![image](https://github.com/user-attachments/assets/821ab988-3ff7-4c2a-bd20-dd58f8ad8912)

![image](https://github.com/user-attachments/assets/e2c237ce-d5c7-4fb8-a060-c8260e25f5fd)

<br>

* Visualization of the **compound 'fumaric acid' for spectrum 4**

```r
# Display the  fit zone corresponding to the compound 'fumaric acid' for the spectrum 4
rq1d$plot_spectra(4, 'fumaric acid', plotmodel=TRUE, plotTrueSpec=FALSE, plotzones=FALSE, 
                  tags='id', legendhoriz=TRUE, verbose=TRUE)
```

![image](https://github.com/user-attachments/assets/abe90865-cb0b-4a51-81e8-8463c19a9606)

![image](https://github.com/user-attachments/assets/c44cd736-172b-4e8e-bce7-4b09f1fe0fcd)

<br>
<hr>

<br>

**References**

   * Guillaume Leleu et al. (2024) Development of a standardized method for metabolite analysis by NMR to assess wine authenticity, IVES Conference Series, OIV, [DOI:10.58233/IMGGSIME](https://doi.org/10.58233/IMGGSIME)
   * Teipel et al. (2020) Application of 1H Nuclear Magnetic Resonance Spectroscopy as Spirit Drinks Screener for Quality and Authenticity Control, Food 9, 1355; [doi:10.3390/foods9101355](https://doi.org/10.3390/foods9101355)

<br>
<hr>

![image](https://github.com/user-attachments/assets/688b053a-7609-4d90-93cf-9d86e72b5199)
&nbsp;&nbsp;
![image](https://github.com/user-attachments/assets/e79e00af-0cae-4175-9c04-9a9c1199476a)