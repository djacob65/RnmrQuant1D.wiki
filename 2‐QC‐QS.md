### PULCON factor

Analyte concentrations are calculated from the intensities (integrals) of their characteristic resonances using the PULCON method (Pulse Length Based Concentration Determination). Basically, this well proven method uses an external standard of known concentration(s) to determine the NMR spectrometer’s response to a specific number of resonating nuclei under given acquisition conditions. This normalised response/sensitivity is called the PULCON factor and its equation is given below:

![image](https://github.com/user-attachments/assets/9929adcd-565f-4059-9f1e-708791ef5212)
![image](https://github.com/user-attachments/assets/38f674c1-f260-4a5f-b390-e253b934046b)

K must in principle be identical for all spectra (samples, QC & QS)

![image](https://github.com/user-attachments/assets/5c40e9eb-f320-4846-8bf5-953420ca83bb)

<br>
[QS.txt](https://github.com/user-attachments/files/18979291/QS.txt)


* Example of a Quality Control spectrum

![image](https://github.com/user-attachments/assets/7925cc52-cdd5-4228-8b87-9b720f4047ae)

<br>

### Calibration table (stds_profil )

* The calibration table should contain exactly 7 columns, namely '_**Type**_', '_**Compound**_', '_**MW**_', '_**NH**_', '_**MC**_', '_**PPM1**_' and '_**PPM2**_'.  The '_**Type**_' column indicates whether it concerns a quality control (QC) or a quantification standard (QS). '_**Compound**_' is the compound name. '_**MW**_', '_**NH**_' and '_**MC**_' are involved in the PULCON factor equation and therefore correspond to the indications given above. '_**PPM1**_' and '_**PPM2**_' is the corresponding range on the spectrum for deconvolution.

![image](https://github.com/user-attachments/assets/a05ccb3b-8639-41f8-be24-cbb9c8397109)

_**Note**_: In the table below, the units of concentrations are in _**mg/l**_. But whatever the unit, care must be taken to ensure that there is consistency in all the data.

![fig2](https://github.com/user-attachments/assets/92d15026-b591-432d-8076-f8f773b1f261)

<br>
<hr>

* References
    * Mak JYW. Determination of Sample Concentrations by PULCON NMR Spectroscopy. Aust J Chem. 2022;75(2):160-164. [doi:10.1071/ch21149](https://pmc.ncbi.nlm.nih.gov/articles/PMC8982991/)
    * Teipel et al. Foods 2020, 9, 1355; [doi:10.3390/foods9101355](https://doi.org/10.3390/foods9101355)
