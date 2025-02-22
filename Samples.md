### Samples file (samples)

![image](https://github.com/user-attachments/assets/592e3c95-ecd8-4b6b-aefc-4ed6e3da47eb)

#### Method  to generate the sample table

```r
library(RnmrQuant1D)

rq1d <- RnmrQuant1D$new()
rq1d$RAWDIR <- 'C:/data/Spectra'
samples <- rq1d$get_samples_table(sequence='noesy')

SAMPLE_FILENAME <- '/data/Metadata/samples.txt'
write.table(samples, file = SAMPLE_FILENAME, quote = F, sep = "\t", row.names = FALSE, col.names = TRUE)
```r

![image](https://github.com/user-attachments/assets/c98c4782-cc3b-4941-9f20-c2e0fb229378)
