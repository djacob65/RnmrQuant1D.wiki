```
==> devtools::check(document = FALSE)

══ Building ═════════════════════════════════════════════════════════════════════════════════════════════════════════════
Setting env vars:
• CFLAGS    : -Wall -pedantic -fdiagnostics-color=always
• CXXFLAGS  : -Wall -pedantic -fdiagnostics-color=always
• CXX11FLAGS: -Wall -pedantic -fdiagnostics-color=always
• CXX14FLAGS: -Wall -pedantic -fdiagnostics-color=always
• CXX17FLAGS: -Wall -pedantic -fdiagnostics-color=always
• CXX20FLAGS: -Wall -pedantic -fdiagnostics-color=always

── R CMD build ──────────────────────────────────────────────────────────────────────────────────────────────────────────
✔  checking for file '/Workdir/git/RnmrQuant1D/RnmrQuant1D_bb/DESCRIPTION' ...
─  preparing 'RnmrQuant1D': (377ms)
✔  checking DESCRIPTION meta-information ...
─  checking for LF line-endings in source and make files and shell scripts
─  checking for empty or unneeded directories
─  building 'RnmrQuant1D_0.1.0.tar.gz'
   
══ Checking ═════════════════════════════════════════════════════════════════════════════════════════════════════════════
Setting env vars:
• _R_CHECK_CRAN_INCOMING_REMOTE_               : FALSE
• _R_CHECK_CRAN_INCOMING_                      : FALSE
• _R_CHECK_FORCE_SUGGESTS_                     : FALSE
• _R_CHECK_PACKAGES_USED_IGNORE_UNUSED_IMPORTS_: FALSE
• NOT_CRAN                                     : true

── R CMD check ──────────────────────────────────────────────────────────────────────────────────────────────────────────
─  using log directory '/Workdir/git/RnmrQuant1D/RnmrQuant1D.Rcheck'
─  using R version 4.3.1 (2023-06-16 ucrt)
─  using platform: x86_64-w64-mingw32 (64-bit)
─  R was compiled by
       gcc.exe (GCC) 12.2.0
       GNU Fortran (GCC) 12.2.0
─  running under: Windows 11 x64 (build 26100)
─  using session charset: UTF-8
─  using options '--no-manual --as-cran'
✔  checking for file 'RnmrQuant1D/DESCRIPTION'
─  checking extension type ... Package
─  this is package 'RnmrQuant1D' version '0.1.0'
─  package encoding: UTF-8
✔  checking package namespace information
✔  checking package dependencies ... 
✔  checking if this is a source package ...
✔  checking if there is a namespace
✔  checking for executable files (600ms)
✔  checking for hidden files and directories ...
✔  checking for portable file names
✔  checking whether package 'RnmrQuant1D' can be installed (4.6s)
✔  checking installed package size ... 
✔  checking package directory
✔  checking for future file timestamps (4.3s)
✔  checking DESCRIPTION meta-information (335ms)
✔  checking top-level files
✔  checking for left-over files ...
✔  checking index information
✔  checking package subdirectories ...
✔  checking R files for non-ASCII characters ... 
✔  checking R files for syntax errors ... 
✔  checking whether the package can be loaded (771ms)
✔  checking whether the package can be loaded with stated dependencies (670ms)
✔  checking whether the package can be unloaded cleanly (764ms)
✔  checking whether the namespace can be loaded with stated dependencies (767ms)
✔  checking whether the namespace can be unloaded cleanly (778ms)
✔  checking loading without being on the library search path (893ms)
✔  checking S3 generic/method consistency (744ms)
✔  checking replacement functions (651ms)
✔  checking foreign function calls (660ms)
✔  checking R code for possible problems (4.5s)
✔  checking Rd files ... 
✔  checking Rd metadata ... 
✔  checking Rd line widths ... 
✔  checking Rd cross-references ... 
✔  checking for missing documentation entries (658ms)
✔  checking for code/documentation mismatches (2s)
✔  checking Rd \usage sections (878ms)
✔  checking Rd contents ... 
✔  checking for unstated dependencies in examples ... 
─  checking examples ... NONE
✔  checking for non-standard things in the check directory
✔  checking for detritus in the temp directory
   
   See
     '/Workdir/git/RnmrQuant1D/RnmrQuant1D.Rcheck/00check.log'
   for details.
   
   
── R CMD check results ───────────────────────────────────────────────────────────────────────────────────────────────
RnmrQuant1D 0.1.0 
Duration: 29.5s

❯ checking dependencies in R code ... NOTE
  Dépendance d'espace de nom dans le champ Imports non importé depuis : 'Rnmr1D'
    All declared Imports should be used.

0 errors ✔ | 0 warnings ✔ | 0 notes ✔

R CMD check succeeded
```
