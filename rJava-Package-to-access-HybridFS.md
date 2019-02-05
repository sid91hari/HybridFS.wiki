**Setup HybridFS package:**

1. Install HybridFS package

`> install.packages("HybridFS")`

2. Load Hybrid FS package

`> library(HybridFS)`

3. Use the HybridFS function on your datasets

`> FS=HybridFS(input.df=tr, target.var.name='Survived')`

`#Error: .onLoad failed in loadNamespace() for 'rJava', details:`

`#  call: fun(libname, pkgname)`

`#  error: JAVA_HOME cannot be determined from the Registry`

**Setup Java Package to install rJava**

rJava package needs to be installed to use HybridFS. It is mandatory to have Java version above 8.0+ to use HybridFS.

1. Install rJava Package

`> install.packages("rJava")`

2. Load rJava package

`> library(rJava)`

`#Error: package or namespace load failed for ‘rJava’ in get(Info[i, 1], envir = env):`

`# lazy-load database 'C:/Users/username/Documents/R/win-library/3.5/rJava/R/rJava.rdb' is corrupt`

**To solve the error**

1. Delete the rJava manually from 'C:/Users/username/Documents/R/win-library/3.5/

2. Install rJava Package

3. Set Java Directory using 'options' command (available in Program Files)

`> options(java.home="C:\\Program Files\\Java\\jdk1.8.0_191\\")`

4. Load rJava package

`> library(rJava)`

`#Warning message:`

`#package ‘rJava’ was built under R version 3.5.2`

5. Use the HybridFS function on your datasets

`> FS=HybridFS(input.df=tr, target.var.name='Survived')`