### Samples file (samples)

* The samples table allow us to make the correspondence between samples and spectra. It must have **_at least 4 columns_** namely : '_**Spectrum**_' (the name of sample spectrum), '_**Samplecode**_' (the name of the repetition; if there's no repetition, it can be the spectrum name), '_**EXPNO**_' (the experience number) and '_**F_dilution**_' (the dilution factor of the corresponding sample). One can have additionnal columns but they are not taken into account. Below, an example of a such samples table :

![image](https://github.com/user-attachments/assets/d8a5d16d-124f-4b8f-bc28-8ef831437313)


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

<br>

* Suppose we have a file giving for each sample the dilution factor as follows:

```r
FDILFILE  <- '/data/Metadata/fdilution.txt'
fdils <- data.frame(read.table(FDILFILE, header=T, sep="\t", dec=".", stringsAsFactors=F))
fdils
```

![image](https://github.com/user-attachments/assets/6f6100c9-1788-44b2-98a1-efb9a1a1054e)

*  We can therefore add the dilution factor column to the sample table:

```r
fdils <- fdils[fdils[,1] %in% samples[,1], ]
samples <- cbind(samples, simplify2array(lapply(samples[,1], function(s){fdils[which(fdils[,1]==s),2][1]})))
colnames(samples)[ncol(samples)] <- 'F_dilution'
rownames(samples) <- 1:nrow(samples)
samples
```

![image](https://github.com/user-attachments/assets/4b75c5bb-9e7c-4daf-8c24-f1c86a1aaa3b)

