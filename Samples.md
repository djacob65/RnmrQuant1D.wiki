### Samples file (samples)

* The samples table allow us to make the correspondence between samples and spectra. It must have at least 3 columns namely : '_**Spectrum**_' (the name of sample spectrum), '_**Samplecode**_' (the name of the repetition; if there's no repetition, it can be the as the spectrum name) and '_**F_dilution**_' (the dilution factor of the corresponding sample). One can have additionnal columns but they are not taken into account. Below, an example of a such samples table :

![image](https://github.com/user-attachments/assets/592e3c95-ecd8-4b6b-aefc-4ed6e3da47eb)

#### Method  to generate the sample table

* It is possible to generate an automatic samples table, from which it will be necessary to add a column for the dilution factors.

```r
library(RnmrQuant1D)

rq1d <- RnmrQuant1D$new()
rq1d$RAWDIR <- 'C:/data/Spectra'
samples <- rq1d$get_samples_table(sequence='noesy')

SAMPLE_FILENAME <- '/data/Metadata/samples.txt'
write.table(samples, file = SAMPLE_FILENAME, quote = F, sep = "\t", row.names = FALSE, col.names = TRUE)
```

![image](https://github.com/user-attachments/assets/15a39987-7a7c-4e34-87e0-193876bdba2a)
