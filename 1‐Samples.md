### Samples file (samples)

* The samples table allow us to make the correspondence between samples and spectra. It must have **_at least 4 columns_** namely : '_**Spectrum**_' (the name of sample spectrum), '_**Samplecode**_' (the name of the repetition; if there's no repetition, it can be the spectrum name), '_**EXPNO**_' (the experience number) and '_**F_dilution**_' (the dilution factor of the corresponding sample). One can have additionnal columns but they are not taken into account.


#### Method  to generate the sample table

* It is possible to generate an automatic samples table, from which it will be necessary to add a column for the dilution factors.

```r
library(RnmrQuant1D)

rq1d <- RnmrQuant1D$new()
rq1d$RAWDIR <- '/data/Spectra'
samples <- rq1d$get_samples_table(sequence='noesy')

SAMPLE_FILENAME <- '/data/Metadata/samples.txt'
write.table(samples, file = SAMPLE_FILENAME, quote = F, sep = "\t", row.names = FALSE, col.names = TRUE)
```

![image](https://github.com/user-attachments/assets/5333a39e-0e36-4eee-8a98-7981afa7fdad)

<br>

* Suppose we have a file giving for each sample the dilution factor as follows:

```r
FDILFILE  <- '/data/Metadata/fdilution.txt'
fdils <- data.frame(read.table(FDILFILE, header=T, sep="\t", dec=".", stringsAsFactors=F))
fdils
```

![image](https://github.com/user-attachments/assets/39f0145c-b43c-4a6f-8ea1-89401c911a0a)

<br>

*  We can therefore add the dilution factor column to the sample table:

```r
fdils <- fdils[fdils[,1] %in% samples[,1], ]
samples <- cbind(samples, simplify2array(lapply(samples[,1], function(s){fdils[which(fdils[,1]==s),2][1]})))
colnames(samples)[ncol(samples)] <- rq1d$FDILfield
rownames(samples) <- 1:nrow(samples)
samples
```

![image](https://github.com/user-attachments/assets/eacc8c82-2b27-477b-a528-2d62fc3fefc5)

<br>
<hr>

![image](https://github.com/user-attachments/assets/688b053a-7609-4d90-93cf-9d86e72b5199)
&nbsp;&nbsp;
![image](https://github.com/user-attachments/assets/e79e00af-0cae-4175-9c04-9a9c1199476a)