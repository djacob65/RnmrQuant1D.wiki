### Samples file (samples)

* The samples table must have at least 3 columns namely : '_**Spectrum**_' (the name of sample spectrum), '_**Samplecode**_' (the name of the repetition; if there's no repetition, it can be the as the spectrum name) and '_**F_dilution**_' (the dilution factor of the corresponding sample). One can have additionnal columns but they are not taken into account. Below, an example of a such samples table :

![image](https://github.com/user-attachments/assets/592e3c95-ecd8-4b6b-aefc-4ed6e3da47eb)

#### Method  to generate the sample table

```r
library(RnmrQuant1D)

rq1d <- RnmrQuant1D$new()
rq1d$RAWDIR <- 'C:/data/Spectra'
samples <- rq1d$get_samples_table(sequence='noesy')

SAMPLE_FILENAME <- '/data/Metadata/samples.txt'
write.table(samples, file = SAMPLE_FILENAME, quote = F, sep = "\t", row.names = FALSE, col.names = TRUE)
```

![image](https://github.com/user-attachments/assets/c98c4782-cc3b-4941-9f20-c2e0fb229378)
