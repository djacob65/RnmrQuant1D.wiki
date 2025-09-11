## Quantification profile check

In case you only want to perform a quantification profile check by integrating the patterns and visualizing them, the following notebook describes all the steps for this.

<br>

* **Step 1 : Initialisation**

   * The spectra set and data organization is the same as described in the home page

```r
library(RnmrQuant1D)

# New instance
rq1d <- RnmrQuant1D$new()

# Populate the instance

# Contexte
rq1d$SEQUENCE <- 'noesy'
rq1d$FIELD <- 500
rq1d$TYPE <- 'Red'

# Paths
rq1d$RAWDIR <- '/data/Spectra'
rq1d$TMPDIR <- '/tmp'

# The profile file - in the form of profile-<Type>-<Sequence>-<Field>.txt
PROFILE_FILENAME <- paste0(paste(c('profile',rq1d$TYPE,rq1d$SEQUENCE,rq1d$FIELD),collapse='-'),'.txt')
PROFILE <- file.path('/data/Profiles', PROFILE_FILENAME)
rq1d$PROFILE <- rq1d$readProfile(PROFILE)

# Read the sample file
# Must contain at least 4 columns, namely Spectrum, Samplecode, EXPNO and F_dilution
SAMPLE_FILENAME <- 'samples.txt'
SAMPLEFILE  <- file.path('/data/Metadata', SAMPLE_FILENAME)
samples <- utils::read.table(SAMPLEFILE, sep="\t", header=T,stringsAsFactors=FALSE)
```

<br>

* **Step 2 : Sample selection**

    * By selecting a subset of samples, this avoids processing too large a set of spectra just to check whether the compounds are correctly identified. It is better to proceed in batches of samples.

```r
# Specify a common pattern for the samples to be selected (NULL for no selection)
#pattern <- NULL
pattern <- '-(12|1c)'
if (!is.null(pattern)) samples <- samples[grep(pattern=pattern, samples[,1], value=FALSE), ]
cat('Nb samples =',nrow(samples),"\n")
rq1d$SAMPLES <- samples
samples
```
```
Nb samples = 6
```
![image](https://github.com/user-attachments/assets/823d9177-d522-4e0c-b916-55bb04c008b8)

<br>

* **Step 3 : Check if data is OK**

```r
cat("----\n")
rq1d$check_samples(verbose=TRUE)
rq1d$check_profile(verbose=TRUE)
cat("----\n")
```
```
OK: /data/Spectra contains some Bruker spectra acquired with a noesy sequence
OK: all spectra reported in the sample table appear to match a spectrum under /data/Spectra
OK: the sample table has at least 4 columns with one named 'F_dilution'
OK: the quantification profile format seems correct
```

<br>

* **Step 4 : Select the zones, then launch the processing**

    * Selecting only one zone at a time allows you to check each compound separately. However, it is possible to select multiple adjacent zones.

```r
zones <- 1
NCPU <- 6

cat('Quantification Zones :', paste(zones,collapse=','),"...\n")
t <- system.time({ rq1d$proc_Integrals(zones, ncpu=NCPU, verbose=2) })
t
```
```
Quantification Zones : 1 ...
user     system     elapsed 
 .68       0.42       12.78 
```

<br>

* **Step 5: Save results into a workbook file (XLSX format)**

   * It is possible to save the results tables in order to keep track.

```r
XLSOUTPUT_FILENAME <- paste0('Output_',Type,'_',Sequence,'_Integral.xlsx')
XLSOUTPUT <- file.path('/data/Metadata',XLSOUTPUT_FILENAME)
rq1d$save_Matrices(XLSOUTPUT, filelist=list(SAMPLEFILE=SAMPLEFILE, PROFILE=PROFILE))
```

<br>

* **Step 6 : Display the matrices**

```r
INT <- rq1d$get_Matrix_Integrals()
cat("Integration:\n"); round(INT)

SNR <- rq1d$get_Matrix_SNR()
cat("SNR:\n"); round(SNR)
```

![image](https://github.com/user-attachments/assets/c7c588c9-5405-4672-908c-5de708cf6af2)

<br>

* **Step 7 : Calculate the CV% for each sample**

    * if samples have repetitions, _i.e._ many _EXPNO_ for the same sequence
```r
M <- rq1d$get_Matrix_CV(INT, nbrep=3)
cat("Repetition CV (%)\n"); print(round(M,2))
```
![image](https://github.com/user-attachments/assets/a4f97a65-346f-4729-a54d-265f011f33bd)

<br>

* **Step 8 : View spectra**

   * To view a spectrum in the zone(s) concerned, simply specify the order number of the spectrum in the sample table.

```r
width <- 'auto'
plotTrueSpec <- plotzones <- FALSE
TAGS <- 'id'
verbose <- TRUE
colspecs <- c('grey90','#86c1db')
colcpmds <- c('#5ba8c9','#5b75c9')

L <- length(unique(samples[,2]))
i <- 1;
plotfunc <- function(L, i) {
    fig <- NULL
    if (L>(i-1))
        fig <- rq1d$displayWidget(rq1d$view_spectra(i, plotTrueSpec=plotTrueSpec, plotzones=plotzones, tags=TAGS, legendhoriz=TRUE, 
                                                       colspecs=colspecs, colcpmds=colcpmds, verbose=verbose), width=width)
    i <<- i + 1
    if (!is.null(fig)) fig
}
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i); plotfunc(L,i)
```
![image](https://github.com/user-attachments/assets/6f89d74d-74aa-4809-87f3-946648ed3922)

_Note : The figure does not represent the actual output which consists of having all spectra one after the other. In order to reduce the size of the figure, the spectra were concatenated in two columns (one for each sample)._

<br>

* **Step 9 : Show a summary table about the deconvolution results**

```r
M <- as.matrix(cbind(rq1d$res$infos[,c(1,6,11,12)],INT[,1:ncol(INT)],SNR[,1:ncol(SNR)]))
if (ncol(INT)==1) { colnames(M)[ncol(M)-1] <- 'INT';  colnames(M)[ncol(M)] <- 'SNR';  }
rownames(M) <- NULL
M
```
![image](https://github.com/user-attachments/assets/eef61539-5c84-47a4-b8f8-3c92f0b6f4ee)

<br>

In the [Complementary tool](https://github.com/djacob65/RnmrQuant1D/wiki/6%E2%80%90Complementary-tool) page we show, using the _NMRProcFlow_ tool, how we can more easily find/verify the right models or rules to identify a targeted compound of interest.

<br>
