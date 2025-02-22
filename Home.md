## RnmrQuant1D

* **Package dedicated to quantification from 1D NMR spectra, including peak fitting and calibration using standard spectra.**

For installation see [Installation](https://github.com/djacob65/RnmrQuant1D/wiki/Installation)

### Example of data preparation and package usage

#### Data preparation

* Let's assume we have our data organized as shown in the figure below:

<table border=0><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/a2e9d9e5-0ca3-4cc9-801f-35f49ca0ad3c"/>
</td>
<td>
<ul>
<li>**Spectra**: set of spectra concerning the samples. There may be for the same sample several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li>QC-QS spectra data</li>
<li>Metadata</li>
<li>Profiles</li>
</ul>
</td></tr></table>

![image](https://github.com/user-attachments/assets/9929adcd-565f-4059-9f1e-708791ef5212)
![image](https://github.com/user-attachments/assets/38f674c1-f260-4a5f-b390-e253b934046b)

K must in principle be identical for all spectra (samples, QC & QS)

![image](https://github.com/user-attachments/assets/5c40e9eb-f320-4846-8bf5-953420ca83bb)
