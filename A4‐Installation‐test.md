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

Installing 27 packages: rngtools, doRNG, iterators, itertools, foreach, randomForest, plyr, RcppArmadillo, RcppParallel, zigg, snow, lazyeval,
 missForest, reshape2, gridExtra, Rfast, doSNOW, crosstalk, RcppDE, speaq, minqa, plotly, XML, signal, ptw, igraph, doParallel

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
<br>

<hr>

* **Perform a simple session**

<br>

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

<br>

```r
sessionInfo()
```
```
R version 4.4.3 (2025-02-28)
Platform: x86_64-pc-linux-gnu
Running under: Ubuntu 22.04.4 LTS

Matrix products: default
BLAS:   /usr/lib/x86_64-linux-gnu/openblas-pthread/libblas.so.3 
LAPACK: /usr/lib/x86_64-linux-gnu/openblas-pthread/libopenblasp-r0.3.20.so;  LAPACK version 3.10.0

locale:
 [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
 [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
 [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
 [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
 [9] LC_ADDRESS=C               LC_TELEPHONE=C            
[11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       

time zone: Etc/UTC
tzcode source: system (glibc)

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
[1] RnmrQuant1D_1.0.0 devtools_2.4.5    usethis_3.1.0    

loaded via a namespace (and not attached):
 [1] tidyselect_1.2.1    viridisLite_0.4.2   IRdisplay_1.1      
 [4] dplyr_1.1.4         fastmap_1.2.0       lazyeval_0.2.2     
 [7] webshot2_0.1.1      promises_1.3.2      XML_3.99-0.18      
[10] digest_0.6.37       mime_0.12           lifecycle_1.0.4    
[13] ellipsis_0.3.2      ptw_1.9-16          processx_3.8.6     
[16] magrittr_2.0.3      compiler_4.4.3      sass_0.4.9         
[19] rlang_1.1.5         tools_4.4.3         igraph_2.1.4       
[22] data.table_1.17.0   htmlwidgets_1.6.4   pkgbuild_1.4.6     
[25] curl_6.2.1          repr_1.1.7          pkgload_1.4.0      
[28] websocket_1.4.2     miniUI_0.1.1.1      pbdZMQ_0.3-13      
[31] purrr_1.0.4         desc_1.4.3          grid_4.4.3         
[34] urlchecker_1.0.1    profvis_0.4.0       xtable_1.8-4       
[37] colorspace_2.1-1    ggplot2_3.5.1       scales_1.3.0       
[40] iterators_1.0.14    MASS_7.3-65         signal_1.8-1       
[43] cli_3.6.4           crayon_1.5.3        generics_0.1.3     
[46] remotes_2.5.0       RcppDE_0.1.8        httr_1.4.7         
[49] sessioninfo_1.2.3   minqa_1.2.8         cachem_1.1.0       
[52] chromote_0.4.0      parallel_4.4.3      BiocManager_1.30.25
[55] base64enc_0.1-3     vctrs_0.6.5         Matrix_1.7-2       
[58] jsonlite_1.9.1      callr_3.7.6         crosstalk_1.2.1    
[61] foreach_1.5.2       plotly_4.10.4       jquerylib_0.1.4    
[64] tidyr_1.3.1         glue_1.8.0          codetools_0.2-20   
[67] ps_1.9.0            DT_0.33             stringi_1.8.4      
[70] gtable_0.3.6        later_1.4.1         munsell_0.5.1      
[73] tibble_3.2.1        pillar_1.10.1       htmltools_0.5.8.1  
[76] IRkernel_1.3.2      R6_2.6.1            doParallel_1.0.17  
[79] evaluate_1.0.3      shiny_1.10.0        lattice_0.22-6     
[82] openxlsx_4.2.8      memoise_2.0.1       bslib_0.9.0        
[85] httpuv_1.6.15       Rcpp_1.0.14         Rnmr1D_1.6.0       
[88] zip_2.3.2           uuid_1.2-1          fs_1.6.5           
[91] pkgconfig_2.0.3 
```
