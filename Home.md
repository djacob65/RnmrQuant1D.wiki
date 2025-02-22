## RnmrQuant1D

* **Package dedicated to quantification from 1D NMR spectra, including peak fitting and calibration using standard spectra.**

For installation see [Installation](https://github.com/djacob65/RnmrQuant1D/wiki/Installation)

### Data preparation

* Let's assume we have our data organized as shown in the figure below. This organization is presented here just as an illustration in order to separate the different data. But nothing prevents having a completely different organization. What is important is just to know where this or that data is stored.

<table style="border: none;"><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/b7be4f21-cbac-40b6-8083-925b4580c332"/>
</td>
<td>
<ul>
<li><b>Spectra</b>: set of spectra concerning the samples. There may be for the same sample several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>QC-QS</b>: QC-QS: set of spectra concerning quality control (QC) and quantification standards (QS). Similarly, there may be several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>Metadata</b>: Files describing the spectral data, namely the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/Samples" target="_about">samples</a> and the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/QC%E2%80%90QS" target="_about">QC-QS</a>. Both of these files are in TSV (tab separated values) format.</li>
<li><b>Profiles</b>: File containing the parameters for deconvolution and quantization, zone by zone. This file will be called <a href="https://github.com/djacob65/RnmrQuant1D/wiki/quantization-profile" target="_about">"quantization profile"</a> hereinafter. It will be described in detail below.</li>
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
<li><b>RData</b>: Directory used to store the results of deconvolution and quantization for each sample. In addition to the RData files linked to the results (one file per sample), an additional RData file is used to store the context of the object used to generate the results. By storing the results in this way, it is possible to exploit them later in a new session. In order to properly separate the results for each sequence (e.g. zgpr, noesy) it is strongly recommended to create a subdirectory for each of the sequences.</li>
</ul>
</td></tr></table>

### Usage

#### Initialization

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
stds_profil <- data.frame(read.table(STDS_FILE, header=T, sep="\t", dec=".", stringsAsFactors=F))

# Read the sample file
# Must contain at least 3 columns, namely Spectrum, Samplecode and F_dilution
SAMPLE_FILENAME <- 'samples.txt'
SAMPLEFILE  <- file.path(METADATADIR, SAMPLE_FILENAME)
samples <- utils::read.table(SAMPLEFILE, sep="\t", header=T,stringsAsFactors=FALSE)

# Output Directories
LOGDIR   <- file.path(OUTDIR,'log');      if (! dir.exists(LOGDIR) )    dir.create(LOGDIR, showWarnings = FALSE)
RDATADIR <- file.path(OUTDIR,'RData'); 	  if (! dir.exists(RDATADIR) )  dir.create(RDATADIR, showWarnings = FALSE)

# Full path of the results file
XLSOUTPUT_FILENAME <- paste0('Output_',Type,'_',Sequence,'_Results.xlsx')
XLSOUTPUT <- file.path(METADATADIR,XLSOUTPUT_FILENAME)
```

#### Create and populate a new instance

```r
library(RnmrQuant1D)

# New instance
rq1d <- RnmrQuant1D$new()

# Populate the instance
rq1d$RAWDIR <- SPECTRADIR
rq1d$QSDIR <- QSDIR
rq1d$TMPDIR <- LOGDIR
rq1d$RDATADIR <- RDATADIR

rq1d$profil <- rq1d$readProfile(PROFILE)
rq1d$stds_profil <- stds_profil

rq1d$samples <- samples

rq1d$sequence <- Sequence
rq1d$Field <- Field
rq1d$Type <- Type

# Check if data is OK
rq1d$check_all(verbose=TRUE)
```

#### Data checking

```r
# Check if data is OK
cat("----\n")
rq1d$check_all(verbose=TRUE)
cat("----\n")
```

![image](https://github.com/user-attachments/assets/f85c7658-bcef-44d3-a6c7-02b2cf488454)


### Calibration verification

```r
# Sub-directories of the QC/QS
QSname <- 'QR20'
QCname <- 'QC20'

QS <- rq1d$get_response_factors(rq1d$QStype, QSname, sequences=c('noesy'), thresfP=6, deconv=TRUE, verbose=1)
QC <- rq1d$get_response_factors(rq1d$QCtype, QCname, sequences=c('noesy'), thresfP=6, deconv=TRUE, verbose=1)

QC_tab <- rq1d$get_QC_estimation(QC, QS, 'noesy')
fig <- rq1d$plot_QC_estimation(QC_tab, 'noesy')

rq1d$displayTable(QC_tab, nbdec=3)
rq1d$displayWidget(fig, width='auto')
```

![image](https://github.com/user-attachments/assets/b70a13b5-bbe1-4d35-8c11-df9f3ddcb342)

![image](https://github.com/user-attachments/assets/092a84c0-d00b-4922-bcf5-0569c41970c1)


### Quantification

```r
# Compute the calibration factor based on the standards for Quantification (QS)
rq1d$proc_fPULCON(QSname, thresfP=6, deconv=TRUE, verbose=1)

# Compute the quantification for each sample
ncpu <- 6
cmpdlist <- c('acetoin', 'choline', 'fumaric acid','maleic acid')
zones <- NULL
reset <- TRUE

# Perform quantization processing - all results will be stored on disk (RData files)
rq1d$proc_Quantification(cmpdlist, zones, ncpu, reset, verbose=1)

# Save all results as a Workbook file (XLSX format)
filelist <- list(SAMPLEFILE=SAMPLEFILE, PROFILE=PROFILE, STDS_FILE=STDS_FILE)
rq1d$save_Results(XLSOUTPUT, filelist)

# Save the RnmrQuant1D instance (rq1d object) into a Rdata file
save(rq1d, file=file.path(RDATADIR,"RQ1D.RData"))
```

<pre>
Raw Spectra Path: C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/S1-AA5 
QS Spectra Path: C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/QC-QS-S1/GLBBI_RB_AJdos-S1_QR20 
Instrument Field = 500 , Wine Type = Red , Sequence = noesy 
Profile: C:/Workdir/Metabolomic/WAP-NMR/Jupyter/Profiles/profile-Red-noesy-500.txt 
Calibration Profile: C:/Workdir/Metabolomic/WAP-NMR/Manips/500_AD/standards-QC-QS-S1.txt 
Samples: C:/Workdir/Metabolomic/WAP-NMR/Manips/500_AD/samples.txt 
Nb samples = 10 

----
OK: C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/S1-AA5 contains some Bruker spectra acquired with a noesy sequence
OK: all spectra reported in the sample table appear to match a spectrum under C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/S1-AA5
OK: the sample table has at least 3 columns with one named 'F_dilution'
OK: C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/QC-QS-S1 contains some Bruker spectra acquired with a noesy sequence
OK: the standard profile format seems correct
OK: some spectra under C:/Workdir/Metabolomic/WAP-NMR/Vin_Test/500_AD/QC-QS-S1 correspond to GLBBI_RB_AJdos-S1_QR20
OK: the quantification profile format seems correct
OK: output directories are correctly defined
----

Compute the ERETIC factor ...
fP = 110277 ,  CV = 0.94 
elapsed time = 2.95 

Do quantification ... 
  1 out of  10 - GLBBI_RB_AJdos-S1_AA5-1 expno =  2 ...OK - duration = 4.50, remaining time =   40 sec - Ended at 2025-02-21 12:51:43.351022    
  2 out of  10 - GLBBI_RB_AJdos-S1_AA5-1 expno =  4 ...OK - duration = 4.80, remaining time =   37 sec - Ended at 2025-02-21 12:51:45.050889    
  3 out of  10 - GLBBI_RB_AJdos-S1_AA5-2 expno =  2 ...OK - duration = 3.84, remaining time =   31 sec - Ended at 2025-02-21 12:51:42.516282    
  4 out of  10 - GLBBI_RB_AJdos-S1_AA5-2 expno =  4 ...OK - duration = 5.22, remaining time =   28 sec - Ended at 2025-02-21 12:51:44.810475    
  5 out of  10 - GLBBI_RB_AJdos-S1_AA5-3 expno =  2 ...OK - duration = 4.83, remaining time =   23 sec - Ended at 2025-02-21 12:51:45.488508    
  6 out of  10 - GLBBI_RB_AJdos-S1_AA5-3 expno =  4 ...OK - duration = 4.90, remaining time =   19 sec - Ended at 2025-02-21 12:51:46.091063    
  7 out of  10 - GLBBI_RB_AJdos-S1_AA5-4 expno =  2 ...OK - duration = 5.29, remaining time =   14 sec - Ended at 2025-02-21 12:51:47.165613    
  8 out of  10 - GLBBI_RB_AJdos-S1_AA5-4 expno =  4 ...OK - duration = 3.87, remaining time =    9 sec - Ended at 2025-02-21 12:51:46.218694    
  9 out of  10 - GLBBI_RB_AJdos-S1_AA5-5 expno =  2 ...OK - duration = 4.24, remaining time =    5 sec - Ended at 2025-02-21 12:51:45.955502    
 10 out of  10 - GLBBI_RB_AJdos-S1_AA5-5 expno =  4 ...OK - duration = 4.05, remaining time =    0 sec - Ended at 2025-02-21 12:51:45.604299    

Results saved into C:/Workdir/Metabolomic/WAP-NMR/Manips/500_AD/500_AD-S1-Red_noesy_Results.xlsx 
Save the RnmrQuant1D instance (rq1d object) into tmp/RData/noesy/RQ1D.RData 
</pre>
![image](https://github.com/user-attachments/assets/664514e1-2da7-4c49-b7ad-4458d9ece553)
![image](https://github.com/user-attachments/assets/24ad8be4-85ae-45f3-b9b7-b7000c387224)

### Plot spectra

* Because all spectra, results & metadata are stored on disk, it is possible to view annotated spectra in a new R session.

```r
library(RnmrQuant1D)

RDATADIR <- 'tmp/RData';
load(file.path(RDATADIR,"RQ1D.RData"))

# Display samples table
rq1d$displayTable(rq1d$samples, nbdec=4)

# Show compound list
cmpdlist <- rq1d$quantpars$cmpdlist
cat("\ncompound list =",paste(cmpdlist, collapse=", "),"\n\n")

# Get all spectra data into memory
rq1d$get_spectra_data()

ID <- sample(1:nrow(rq1d$samples),1)            # choose a spectrum in the sample list
cmpd <- cmpdlist[sample(1:length(cmpdlist),1)]  # choose compound name present in the compound list provided at step 4

# Display the  fit zone corresponding to the compound
rq1d$plot_spectra(ID, cmpd, plotmodel=TRUE, plotTrueSpec=FALSE, plotzones=FALSE, tags='id', legendhoriz=TRUE, verbose=TRUE)
```



