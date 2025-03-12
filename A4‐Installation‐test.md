### Installation test

* performed on [Google Colab](https://colab.research.google.com/drive/10HnEXK5Y1EU5kpaFyaSm6rmhou6diivU)

```r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(c("impute","MassSpecWavelet"))

if (!require("devtools")) install.packages("devtools")
devtools::install_github("INRA/Rnmr1D", dependencies = TRUE)

devtools::install_github("djacob65/RnmrQuant1D", dependencies = TRUE)
```
```
Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)

'getOption("repos")' replaces Bioconductor standard repositories, see
'help("repositories", package = "BiocManager")' for details.
Replacement repositories:
    CRAN: https://cran.rstudio.com

Bioconductor version 3.20 (BiocManager 1.30.25), R 4.4.3 (2025-02-28)

Installing package(s) 'BiocVersion', 'impute', 'MassSpecWavelet'

Old packages: 'Matrix'

Loading required package: devtools

Loading required package: usethis

Downloading GitHub repo INRA/Rnmr1D@HEAD

rngtools     (NA -> 1.5.2    ) [CRAN]
doRNG        (NA -> 1.8.6.1  ) [CRAN]
iterators    (NA -> 1.0.14   ) [CRAN]
itertools    (NA -> 0.1-3    ) [CRAN]
foreach      (NA -> 1.5.2    ) [CRAN]
randomForest (NA -> 4.7-1.2  ) [CRAN]
plyr         (NA -> 1.8.9    ) [CRAN]
RcppArmad... (NA -> 14.2.3-1 ) [CRAN]
RcppParallel (NA -> 5.1.10   ) [CRAN]
zigg         (NA -> 0.0.2    ) [CRAN]
snow         (NA -> 0.4-4    ) [CRAN]
lazyeval     (NA -> 0.2.2    ) [CRAN]
missForest   (NA -> 1.5      ) [CRAN]
reshape2     (NA -> 1.4.4    ) [CRAN]
gridExtra    (NA -> 2.3      ) [CRAN]
Rfast        (NA -> 2.1.5    ) [CRAN]
doSNOW       (NA -> 1.0.20   ) [CRAN]
crosstalk    (NA -> 1.2.1    ) [CRAN]
RcppDE       (NA -> 0.1.8    ) [CRAN]
speaq        (NA -> 2.7.0    ) [CRAN]
minqa        (NA -> 1.2.8    ) [CRAN]
plotly       (NA -> 4.10.4   ) [CRAN]
XML          (NA -> 3.99-0.18) [CRAN]
signal       (NA -> 1.8-1    ) [CRAN]
ptw          (NA -> 1.9-16   ) [CRAN]
igraph       (NA -> 2.1.4    ) [CRAN]
doParallel   (NA -> 1.0.17   ) [CRAN]
Skipping 2 packages not available: impute, MassSpecWavelet

Installing 27 packages: rngtools, doRNG, iterators, itertools, foreach, randomForest, plyr, RcppArmadillo, RcppParallel, zigg, snow, lazyeval, missForest, reshape2, gridExtra, Rfast, doSNOW, crosstalk, RcppDE, speaq, minqa, plotly, XML, signal, ptw, igraph, doParallel

Installing packages into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)

── R CMD build ─────────────────────────────────────────────────────────────────
* checking for file ‘/tmp/Rtmpgj9RC6/remotes13178e1b3ba/INRA-Rnmr1D-7ddf822/DESCRIPTION’ ... OK
* preparing ‘Rnmr1D’:
* checking DESCRIPTION meta-information ... OK
* cleaning src
* checking for LF line-endings in source and make files and shell scripts
* checking for empty or unneeded directories
* building ‘Rnmr1D_1.6.0.tar.gz’

Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)

Downloading GitHub repo djacob65/RnmrQuant1D@HEAD

AsioHeaders (NA           -> 1.22.1-2    ) [CRAN]
websocket   (NA           -> 1.4.2       ) [CRAN]
chromote    (NA           -> 0.4.0       ) [CRAN]
webshot2    (NA           -> 0.1.1       ) [CRAN]
openxlsx    (NA           -> 4.2.8       ) [CRAN]
DT          (NA           -> 0.33        ) [CRAN]
Rnmr1D      (7ddf822fe... -> 0467ca70b...) [GitHub]
Skipping 2 packages not available: MassSpecWavelet, impute

Installing 6 packages: AsioHeaders, websocket, chromote, webshot2, openxlsx, DT

Installing packages into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)

Downloading GitHub repo INRA/Rnmr1D@HEAD


Skipping 2 packages not available: MassSpecWavelet, impute

── R CMD build ─────────────────────────────────────────────────────────────────
* checking for file ‘/tmp/Rtmpgj9RC6/remotes131488f766a/INRA-Rnmr1D-0467ca7/DESCRIPTION’ ... OK
* preparing ‘Rnmr1D’:
* checking DESCRIPTION meta-information ... OK
* cleaning src
* checking for LF line-endings in source and make files and shell scripts
* checking for empty or unneeded directories
* building ‘Rnmr1D_1.6.0.tar.gz’

Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)

── R CMD build ─────────────────────────────────────────────────────────────────
* checking for file ‘/tmp/Rtmpgj9RC6/remotes13145a57f85/djacob65-RnmrQuant1D-439a429/DESCRIPTION’ ... OK
* preparing ‘RnmrQuant1D’:
* checking DESCRIPTION meta-information ... OK
* excluding invalid files
Subdirectory 'man' contains invalid file names:
  ‘RnmrQuant1D.html’
* checking for LF line-endings in source and make files and shell scripts
* checking for empty or unneeded directories
* building ‘RnmrQuant1D_1.0.0.tar.gz’

Installing package into ‘/usr/local/lib/R/site-library’
(as ‘lib’ is unspecified)
```

* Perform a simple session

```r
library(RnmrQuant1D)

# Create a new RnmrQuant1D instance
rq1d <- RnmrQuant1D$new()

# NMR sequence
rq1d$SEQUENCE <- 'noesy'
rq1d$FIELD <- 500
rq1d$TYPE <- 'Red'

# Path of the Samples/ QC-QS spectra directory
system("gdown --id 1JhIZOx6Q8kvtAKQCM4_G6KDb2MwU5ls1")
unzip(zipfile="S3-AA5.zip", exdir=".")
rq1d$RAWDIR <- rq1d$QSDIR <- '/content/S3-AA5'

# Read the sample file
# Must contain at least 4 columns, namely Spectrum, Samplecode, EXPNO and F_dilution
system("gdown --id 1iaW5IY1SAF5hUgJVXwElSujKdsZXT_qJ")
rq1d$SAMPLES <- utils::read.table('samples-S3.txt', sep="\t", header=T,stringsAsFactors=FALSE)
rq1d$check_samples(verbose=TRUE)

# Read the quantification profile
system("gdown --id 14NQoo2RDI_8GcwLIKmy3kYd3eWbkKpX8")
rq1d$PROFILE <- rq1d$readProfile('profile-AJdos-S3-Red-noesy-500.txt')
rq1d$check_profile(verbose=TRUE)

# Read the calibration profile
system("gdown --id 1LC3LKEgN9GkAe1KWrkK3GzCgqcIOFuuX")
STDS_FILE <- 'standards-QC-QS.txt'
rq1d$CALIBRATION <- data.frame(read.table(STDS_FILE, header=T, sep="\t", dec=".", stringsAsFactors=F))

# QC & QS names
QSname <- 'GLBBI_RB_AJdos-S3-b_QR20'
QCname <- 'GLBBI_RB_AJdos-S3-b_QC20'

# Check if all input data are OK
rq1d$check_calibration(QCname, QSname, verbose=TRUE)
```
```
OK: /content/S3-AA5 contains some Bruker spectra acquired with a noesy sequence
OK: all spectra reported in the sample table appear to match a spectrum under /content/S3-AA5
OK: the sample table has at least 4 columns with one named 'F_dilution'
OK: the quantification profile format seems correct
OK: /content/S3-AA5 contains some Bruker spectra acquired with a noesy sequence
OK: the standard profile format seems correct
OK: some spectra under /content/S3-AA5 correspond to GLBBI_RB_AJdos-S3-b_QC20
OK: some spectra under /content/S3-AA5 correspond to GLBBI_RB_AJdos-S3-b_QR20```
```
