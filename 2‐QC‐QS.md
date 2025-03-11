### PULCON factor

Analyte concentrations are calculated from the intensities (integrals) of their characteristic resonances using the PULCON method (Pulse Length Based Concentration Determination). Basically, this well proven method uses an external standard of known concentration(s) to determine the NMR spectrometer’s response to a specific number of resonating nuclei under given acquisition conditions. This normalised response/sensitivity is called the PULCON factor and its equation is given below:

![image](https://github.com/user-attachments/assets/9929adcd-565f-4059-9f1e-708791ef5212)
![image](https://github.com/user-attachments/assets/38f674c1-f260-4a5f-b390-e253b934046b)

K must in principle be identical for all spectra (samples, QC & QS)

![image](https://github.com/user-attachments/assets/5c40e9eb-f320-4846-8bf5-953420ca83bb)

<br>

* Example of a Quality Control spectrum

![image](https://github.com/user-attachments/assets/7925cc52-cdd5-4228-8b87-9b720f4047ae)

<br>

### Calibration table (stds_profil )

* The calibration table should contain exactly **7 columns**, namely '_**Type**_', '_**Compound**_', '_**MW**_', '_**NH**_', '_**MC**_', '_**PPM1**_' and '_**PPM2**_'.  The '_**Type**_' column indicates whether it concerns a quality control (QC) or a quantification standard (QS). '_**Compound**_' is the compound name. '_**MW**_', '_**NH**_' and '_**MC**_' are involved in the PULCON factor equation and therefore correspond to the indications given above. '_**PPM1**_' and '_**PPM2**_' is the corresponding range on the spectrum for deconvolution.

![image](https://github.com/user-attachments/assets/a05ccb3b-8639-41f8-be24-cbb9c8397109)

_**Note**_: In the table below, the units of concentrations are in _**mg/l**_. But whatever the unit, care must be taken to ensure that there is consistency in all the data.

<br>
<br>

### Example of RnmrQuant1D session for QC-QS checking

* To be able to achieve insights into the quantitative composition of samples,  we proceed to calculate the [PULCON](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/) correction factor for samples of both quantification standards (QS) and quality controls (QC).

* Then, to be compliant with the international standard [ISO 17025](https://en.wikipedia.org/wiki/ISO/IEC_17025) which demands the check and confirmation of a standard-based quantification by an independently prepared control solution, we now **check that the QC concentration can actually be estimated with a good precision**.

<br>

* **Step 1** : Initialization

```r
library(RnmrQuant1D)

# Create a new RnmrQuant1D instance 
rq1d <- RnmrQuant1D$new()

# Path of the QC-QS spectra directory 
rq1d$QSDIR <- '/data/QC-QS'

# NMR sequence
rq1d$SEQUENCE <- 'noesy'

# Read the calibration profile
STDS_FILE <- '/data/Metadata/standards-QC-QS.txt'
rq1d$CALIBRATION <- data.frame(read.table(STDS_FILE, header=T, sep="\t", dec=".", stringsAsFactors=F))

# QC & QS names
QSname <- 'GLBBI_RB_AJdos-S3-b_QR20'
QCname <- 'GLBBI_RB_AJdos-S3-b_QC20'

# Check if all input data are OK
rq1d$check_calibration(QCname, QSname, verbose=TRUE)
```
```
OK: /data/QC-QS contains some Bruker spectra acquired with a noesy sequence
OK: the standard profile format seems correct
OK: some spectra under /data/QC-QS correspond to GLBBI_RB_AJdos-S3-b_QC20
OK: some spectra under /data/QC-QS correspond to GLBBI_RB_AJdos-S3-b_QR20
```

<br>

* **Step 2** : Compute the PULCON factor for the QS

```r
cat("PULCON Factor for QS\n")
QS <- rq1d$get_response_factors(rq1d$QStype, QSname, thresfP=6, deconv=TRUE, verbose=1)
rq1d$displayTable(rq1d$get_factor_table(QS), nbdec=2)
QS$fPUL
cat("\n")

```
```
PULCON Factor for QS
GLBBI_RB_AJdos-S3-b_QR20 ...
noesy ...
```
![image](https://github.com/user-attachments/assets/d10393d7-4825-4831-b680-f20a9ad1914a)

![image](https://github.com/user-attachments/assets/bcbd35ef-1561-4ecd-9fd9-47e94a327d6f)

<br>

* **Step 3** : Compute the PULCON factor for the QC

```r
cat("PULCON Factor for QC\n")
QC <- rq1d$get_response_factors(rq1d$QCtype, QCname, thresfP=6, deconv=TRUE, verbose=1)
rq1d$displayTable(rq1d$get_factor_table(QC), nbdec=2)
QC$fPUL
cat("\n")
```
```
PULCON Factor for QC
GLBBI_RB_AJdos-S3-b_QC20 ...
noesy ...
```
![image](https://github.com/user-attachments/assets/18c53a2d-fd87-457a-94b4-50e419faf644)

![image](https://github.com/user-attachments/assets/f1798b10-b5ba-44c2-a063-96c468b35972)

<br>

* **Step 4** : Estimation of the compound concentrations (QC) based on the PULCON factor (QS) 

```r
QC_tab <- rq1d$get_QC_estimation(QC, QS)
fig <- rq1d$plot_QC_estimation(QC_tab)

# Display the estimation table
rq1d$displayTable(QC_tab, nbdec=3)

# plot the regression result for the QC concentration estimation
rq1d$displayWidget(fig, width=width)
```
```
Quality Control for noesy sequence
R-squared = 0.995 
Rate = 0.9728 , Intercept = 0.0218 
```
![image](https://github.com/user-attachments/assets/0393269c-3339-4c04-88f0-edaadca692a1)

![image](https://github.com/user-attachments/assets/c677ec62-82f5-4404-9da5-a7b12f632917)

<br>
<hr>

* References
    * Mak JYW. Determination of Sample Concentrations by PULCON NMR Spectroscopy. Aust J Chem. 2022;75(2):160-164. [doi:10.1071/ch21149](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/)
    * Teipel et al. Foods 2020, 9, 1355; [doi:10.3390/foods9101355](https://doi.org/10.3390/foods9101355)

<br>
<hr>

![image](https://github.com/user-attachments/assets/688b053a-7609-4d90-93cf-9d86e72b5199)
&nbsp;&nbsp;
![image](https://github.com/user-attachments/assets/e79e00af-0cae-4175-9c04-9a9c1199476a)