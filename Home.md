![image](https://github.com/user-attachments/assets/7d63db13-80d1-4a22-9a3c-7da00aaa5345)

**Package dedicated to 1D proton NMR quantification, including peak fitting and based on external calibration using standard spectra.**

This package was initially developed as part of an [ANR project on wine authenticity](https://anr.fr/Project-ANR-21-CE21-0014). However, it is generic enough to be used on other biological and/or food matrices. This involves the implementation of an analytical protocol allowing quantification from an external standard (see references).

<br>

## Workflow for 1D proton NMR quantification

The figure below shows the complete workflow for absolute quantification of compounds implemented in the _RnmrQuant1D_ package. 

<img width="1132" height="432" alt="image" src="https://github.com/user-attachments/assets/c1c97561-94af-4720-8465-4ddccf06aaa6" />

The approach is based on
* an internal peak peaking followed by a deconvolution, also called peak fitting.
* an identification of the zones for each compound using a quantification profile, grouping all the parameters in the same file.
* a calibration using external standards.

<br>

The preliminary step consists of preparing all the spectra (samples, standards, and quality control), as well as the three files necessary for proper operation (sample list, standards and quality control, and quantification profile).

Then, the 5 steps to follow to carry out absolute quantifications using the _RnmrQuant1D_ package are list below:

* **_Step 1_**: Generate the [Sample File](https://github.com/djacob65/RnmrQuant1D/wiki/1%E2%80%90Samples)
* **_Step 2_**: Check the [Quantification Profile](https://github.com/djacob65/RnmrQuant1D/wiki/4%E2%80%90profile%E2%80%90check)
* **_Step 3_**: Check if the calibration is good with a quality control ([QC-QS](https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS))
* **_Step 4_**: Calculate all absolute quantifications
* **_Step 5_**: Check certain zones or compounds

While the steps 1,2 & 3 have their own dedicated page, the preliminary step, steps 4 & 5 are described below.

<br>

## Data preparation

The spectra set that serve us as an example concerns 1 wine sample on which we have added compounds dosed with 4 concentration levels. Taking into account the sample without addition, this makes 5 samples with 3 repetitions,  or **15 spectra** in total, acquired using a **noesy sequence** with presaturation on water and ethanol, on a _Bruker 500MHz AVANCE III_ NMR spectrometer.

The spectra set can be downloaded at https://sourceforge.net/projects/wapnmr/files/

* Let's assume we have our data organized as shown in the figure below. This organization is presented here _just as an illustration_ in order to separate the different data. But nothing prevents having a completely different organization. What is important is just to know where this or that data is stored.

<table style="border: none;"><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/3238d7b6-979f-45c1-bcdc-da1c1061c57d"/>
</td>
<td>
<ul>
<li><b>Spectra</b>: set of spectra concerning the samples. There may be for the same sample several repetitions acquired according to one or more sequences (<i>zgpr</i>, <i>noesy</i>).</li>
<li><b>QC-QS</b>: QC-QS: set of spectra concerning quality control (QC) and quantification standards (QS). Similarly, there may be several repetitions acquired according to one or more sequences (<i>zgpr</i>, <i>noesy</i>).</li>
<li><b>Metadata</b>: Files describing the spectral data, namely the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/1%E2%80%90Samples" target="_about">samples</a> and the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/2%E2%80%90QC%E2%80%90QS" target="_about">QC-QS</a>. Both of these files are in <i>TSV</i> (tab separated values) format.</li>
<li><b>Profiles</b>: Files containing the parameters for deconvolution and quantification, zone by zone. These files will be called <a href="https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile" target="_about">"quantification profile"</a> hereinafter.</li>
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
<li><b>RData</b>: Directory used to store the results of deconvolution and quantification for each sample. In addition to the <i>RData</i> files linked to the results (one file per sample), an additional <i>RData</i> file is used to store the context of the object used to generate the results. By storing the results in this way, it is possible to exploit them later in a new session. In order to properly separate the results for each sequence (e.g. <i>zgpr</i>, <i>noesy</i>) it is strongly recommended to create a subdirectory for each of the sequences.</li>
</ul>
</td></tr></table>

<br>

## Usage

* **_Note_**: Using a notebook application like [Jupyter](https://jupyter.org/) is very relevant for this type of processing. Indeed, not only does it allow us to easily replay the workflow after changing one or two parameters, but it also allows us to easily save the notebook by preserving the outputs produced with the code and parameters. Check out  online a [set of Jupyter notebooks](https://github.com/djacob65/JNBrq1d) using _RnmrQuant1D_.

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
PROFILE_FILENAME <- paste0(paste(c('profile',Type,Sequence,Field),collapse='-'),'.txt')
PROFILE <- file.path(PROFILEDIR, PROFILE_FILENAME)

# Read the calibration profile
STDS_FILENAME <- 'standards-QC-QS.txt'
STDS_FILE <- file.path(PROFILEDIR,STDS_FILENAME)
stds_profile <- data.frame(read.table(STDS_FILE, header=T, sep="\t", dec=".", stringsAsFactors=F))

# Read the sample file
# Must contain at least 4 columns, namely Spectrum, Samplecode, EXPNO and F_dilution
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

* From the previously initialized variables, we should create a new instance of the _RnmrQuant1D_ object and populate it with these variables.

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
rq1d$PROFILE <- rq1d$readProfile(PROFILE)
rq1d$CALIBRATION <- stds_profile
rq1d$SAMPLES <- samples

# Contexte
rq1d$SEQUENCE <- Sequence
rq1d$FIELD <- Field
rq1d$TYPE <- Type
```
<br>

### Data checking

* We need to check with the '_check_all_' method (with _verbose_ set to _TRUE_) if all the data mentioned in the instance are correct and consistent.

```r
# Check if data is OK
rq1d$check_all(verbose=TRUE)
```
```
OK: /data/Spectra contains some Bruker spectra acquired with a noesy sequence
OK: all spectra reported in the sample table appear to match a spectrum under /data/Spectra
OK: the sample table has at least 4 columns with one named 'F_dilution'
OK: /data/QC-QS contains some Bruker spectra acquired with a noesy sequence
OK: the standard profile format seems correct
OK: the quantification profile format seems correct
OK: output directories are correctly defined
Success: 0 errors,  0 warnings
```

<br>

### NMR Quantification

* Analyte concentrations are calculated from the intensities (integrals) of their characteristic resonances using the [PULCON method](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/) (Pulse Length Based Concentration Determination). So we first need to **calculate the PULCON factor**. The results are stored in the _RnmrQuant1D_ instance (i.e _rq1d_).

```r
# Compute the calibration factor based on the standards for Quantification (QS)
rq1d$proc_fPULCON(QSname, thresfP=6, verbose=1)
```
```
Compute the PULCON factor ...
fP = 110277 ,  CV = 0.94 
elapsed time = 2.95 
```

See an [example of log for QC-QS](https://github.com/djacob65/RnmrQuant1D/wiki/A1%E2%80%90Example-of-log-for-QC%E2%80%90QS)

<br>

* Then we can proceed to **calculate all or part of the targeted compound concentration** in the samples relying on the [quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile).

```r
# Compute the quantification for each sample
ncpu <- 6
cmpdlist <- c('valine', 'isoleucine', 'threonine', 'citric acid', 'myo-inositol')
zones <- NULL
reset <- TRUE

# Perform quantification processing - all results will be stored on disk (RData files)
rq1d$proc_Quantification(cmpdlist, zones, ncpu, reset, verbose=1)
```
```
Do quantification ... 
  1 out of  15 - GLBBI_RB_AJdos-S3_AA5-10 expno =  2 ...OK - duration = 3.61, remaining time =   51 sec
  2 out of  15 - GLBBI_RB_AJdos-S3_AA5-10 expno =  4 ...OK - duration = 4.11, remaining time =   50 sec
  3 out of  15 - GLBBI_RB_AJdos-S3_AA5-10 expno =  6 ...OK - duration = 4.03, remaining time =   47 sec
  4 out of  15 - GLBBI_RB_AJdos-S3_AA5-11 expno =  2 ...OK - duration = 4.19, remaining time =   44 sec
  5 out of  15 - GLBBI_RB_AJdos-S3_AA5-11 expno =  4 ...OK - duration = 4.05, remaining time =   40 sec
  6 out of  15 - GLBBI_RB_AJdos-S3_AA5-11 expno =  6 ...OK - duration = 3.96, remaining time =   36 sec
  7 out of  15 - GLBBI_RB_AJdos-S3_AA5-12 expno =  2 ...OK - duration = 4.00, remaining time =   32 sec
  8 out of  15 - GLBBI_RB_AJdos-S3_AA5-12 expno =  4 ...OK - duration = 3.90, remaining time =   28 sec
  9 out of  15 - GLBBI_RB_AJdos-S3_AA5-12 expno =  6 ...OK - duration = 4.31, remaining time =   24 sec
 10 out of  15 - GLBBI_RB_AJdos-S3_AA5-13 expno =  2 ...OK - duration = 4.49, remaining time =   20 sec
 11 out of  15 - GLBBI_RB_AJdos-S3_AA5-13 expno =  4 ...OK - duration = 4.12, remaining time =   16 sec
 12 out of  15 - GLBBI_RB_AJdos-S3_AA5-13 expno =  6 ...OK - duration = 4.10, remaining time =   12 sec
 13 out of  15 - GLBBI_RB_AJdos-S3_AA5-1c expno =  2 ...OK - duration = 5.03, remaining time =    8 sec
 14 out of  15 - GLBBI_RB_AJdos-S3_AA5-1c expno =  4 ...OK - duration = 4.45, remaining time =    4 sec
 15 out of  15 - GLBBI_RB_AJdos-S3_AA5-1c expno =  6 ...OK - duration = 4.69, remaining time =    0 sec
```

See the [output data structure](https://github.com/djacob65/RnmrQuant1D/wiki/5%E2%80%90Output-data-structure) 
and an [example of log for samples](https://github.com/djacob65/RnmrQuant1D/wiki/A2%E2%80%90Example-of-log-for-samples)

<br>

* We now **save all results into a workbook** (_XLSX_ file) and also the whole context of the _RnmrQuant1D_ instance into a _RData_ file.

```r
# Save all results as a Workbook file (XLSX format)
filelist <- list(SAMPLEFILE=SAMPLEFILE, PROFILE=PROFILE, CALIBRATION=STDS_FILE)
rq1d$save_Results(XLSOUTPUT, filelist)

# Save the RnmrQuant1D instance (rq1d object) into a RData file
save(rq1d, file=file.path(RDATADIR,"RQ1D.RData"))
```
```
Results saved into /data/Metadata/500_AD-S3-Red_noesy_Results.xlsx 
Save the RnmrQuant1D instance (rq1d object) into /tmp/RData/noesy/RQ1D.RData 
```

<br>

* **Logs and RData files** are stored under the _TMPDIR_ (/tmp) as shown below:

![image](https://github.com/user-attachments/assets/cdb1a25f-9307-45be-a8c3-858118b2c8d8)

<br>

* **Results file in XLSX format** generated automatically with several tabs

<img width="1092" height="520" alt="image" src="https://github.com/user-attachments/assets/608be703-78ac-4dfa-bbd5-93c5a4e36ef8" />

1. The table of samples with several information including the width at half-height of the TMSP
2. The table of integrations Samples X Compounds 
3. The table of SNR Samples X Compounds
4. The table of Quantification Samples X Compounds
5. The calibration profile
6. The quantification profile
7. Context information

<br>

* We can also **check the deconvolution quality** of a particular zone
   * **_R2_** is R-square value of the fit
   * **_Int. Diff %_** is the integration difference in percent between the sample spectrum and the model spectrum for the same zone.  

```r
out <- rq1d$get_output_results()
rq1d$displayTable(out$fitinfos[out$fitinfos$zone==1, ], nbdec=3)
```

<img width="1127" height="512" alt="image" src="https://github.com/user-attachments/assets/9d06b1a6-37c0-42f2-8289-466ea790bf48" />

<br>

### Spectra visualization

* Because all spectra, results & metadata are stored on disk, it is possible to view annotated spectra in a new R session.

```r
library(RnmrQuant1D)

RDATADIR <- 'tmp/RData/noesy';
load(file.path(RDATADIR,"RQ1D.RData"))

# Display samples table
rq1d$displayTable(rq1d$SAMPLES, nbdec=4)
```

<img width="1090" height="522" alt="image" src="https://github.com/user-attachments/assets/ccc4d31a-2716-44cd-9a99-da0c1b0b4773" />

```r
# Show compound list
cmpdlist <- rq1d$quantpars$cmpdlist
cat("\ncompound list =",paste(cmpdlist, collapse=", "),"\n\n")
```
```
compound list = valine, isoleucine, threonine, citric acid, myo-inositol 
```

<br>

* Suppose we want to visually check the deconvolution for some quantifications. In the table of integrations shown below, we have framed two cells in red color, corresponding respectively to the compound '**_myo-inositol_**' for spectrum **_1_**, and '**_valine_**' for spectrum **_7_**.

<img width="942" height="422" alt="image" src="https://github.com/user-attachments/assets/e39ba5f4-2e32-470c-9922-c37d6c04d163" />

<b>Note</b>: <i>Some integrations are missing due to constraints applied to the patterns. For example, valine is sometimes very overlapped by isoleucine (samples 10 and 13). This results in peaks with very strong dissimilarities between them. By applying constraints (by the limiting ratio between the peaks) this avoids having aberrant values ​​by not quantifying the compound. See [Quantification profile](https://github.com/djacob65/RnmrQuant1D/wiki/3%E2%80%90Quantification-profile#peak-quantification)</i>
<br>

* We must first **retrieve into the RnmrQuant1D instance (rq1d object) all the spectral data** stored on disk (see above).

```r
# Get all spectra data into memory
rq1d$get_spectra_data()
```

<br>

* Visualization of the **compound 'myo-inositol' for spectrum 1**

```r
colspecs <- c('grey90','#86c1db')
colcpmds <- c('#5ba8c9','#5b75c9')

# Display the  fit zone corresponding to the compound 'myo-inositol' for the spectrum 1
rq1d$plot_spectra(1, 'myo-inositol', plotmodel=TRUE, plotTrueSpec=FALSE, plotzones=FALSE, 
                  tags='id', legendhoriz=TRUE, colspecs=colspecs, colcpmds=colcpmds, verbose=TRUE)
```

<img width="1037" height="500" alt="image" src="https://github.com/user-attachments/assets/00e30f67-0b1a-42eb-8d40-315bedd61068" />

<br>

* Visualization of the **compound 'valine' for spectrum 7**

```r
# Display the  fit zone corresponding to the compound 'valine' for the spectrum 7
rq1d$plot_spectra(7, 'valine', plotmodel=TRUE, plotTrueSpec=FALSE, plotzones=FALSE, 
                  tags='id', legendhoriz=TRUE, colspecs=colspecs, colcpmds=colcpmds, verbose=TRUE)
```

<img width="972" height="520" alt="image" src="https://github.com/user-attachments/assets/85e25a86-8fdd-44ca-8280-da00f1263aa3" />

<br>
<hr>

<br>

**References**

   * Guillaume Leleu et al. (2024) Development of a standardized method for metabolite analysis by NMR to assess wine authenticity, IVES Conference Series, OIV, [doi:10.58233/IMGGSIME](https://doi.org/10.58233/IMGGSIME)
   * Guillaume Leleu et al. (2026 ) 1H-NMR analysis of wine metabolites: Method development and validation, molecules, 31 (1), [doi:10.3390/molecules31010065](https://doi.org/10.3390/molecules31010065)
   * Daniel Jacob. RnmrQuant1D: a package dedicated to 1D proton NMR quantification. 17 JS RFMF - Juin 2025, Paris (France). [⟨hal-05157597⟩](https://hal.inrae.fr/hal-05157597v1)
   * Teipel et al. (2020) Application of 1H Nuclear Magnetic Resonance Spectroscopy as Spirit Drinks Screener for Quality and Authenticity Control, Food 9, 1355; [doi:10.3390/foods9101355](https://doi.org/10.3390/foods9101355)

<br>
