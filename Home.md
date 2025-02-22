## RnmrQuant1D

* **Package dedicated to quantification from 1D NMR spectra, including peak fitting and calibration using standard spectra.**

For installation see [Installation](https://github.com/djacob65/RnmrQuant1D/wiki/Installation)

### Example of data preparation and package usage

#### Data preparation

* Let's assume we have our data organized as shown in the figure below:

<table border=0><tr><td width="300px">
<p align="center">
<img src="https://github.com/user-attachments/assets/b7be4f21-cbac-40b6-8083-925b4580c332"/>
</td>
<td>
<ul>
<li><b>Spectra</b>: set of spectra concerning the samples. There may be for the same sample several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>QC-QS</b>: QC-QS: set of spectra concerning quality control (QC) and quantification standards (QS). Similarly, there may be several repetitions acquired according to one or more sequences (zgpr, noesy).</li>
<li><b>Metadata</b>: Files describing the spectral data, namely the samples and the <a href="https://github.com/djacob65/RnmrQuant1D/wiki/QC%E2%80%90QS" target="_about">QC-QS</a>. Both of these files are in TSV (tab separated values) format.</li>
<li><b>Profiles</b>: File containing the parameters for deconvolution and quantization, zone by zone. This file will be called "quantization profile" hereinafter. It will be described in detail below.</li>
</ul>
</td></tr></table>

![image](https://github.com/user-attachments/assets/9929adcd-565f-4059-9f1e-708791ef5212)
![image](https://github.com/user-attachments/assets/38f674c1-f260-4a5f-b390-e253b934046b)

K must in principle be identical for all spectra (samples, QC & QS)

![image](https://github.com/user-attachments/assets/5c40e9eb-f320-4846-8bf5-953420ca83bb)
