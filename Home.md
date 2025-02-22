## RnmrQuant1D

* **Package dedicated to quantification from 1D NMR spectra, including peak fitting and calibration using standard spectra.**

For installation see [Installation](https://github.com/djacob65/RnmrQuant1D/wiki/Installation)

### Data preparation

* Let's assume we have our data organized as shown in the figure below. This organization is presented here just as an illustration in order to separate the different data. But nothing prevents having a completely different organization. What is important is just to know where this or that data is stored.

<table border=0><tr><td width="300px">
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

#### Create and populate a new instance

#### Data checking

![image](https://github.com/user-attachments/assets/f85c7658-bcef-44d3-a6c7-02b2cf488454)


