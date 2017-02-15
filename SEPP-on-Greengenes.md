To run SEPP on Greengenes, download [this package](https://drive.google.com/open?id=0B0lcoFFOYQf8SUhHNHpIcXNjY0E) and unzip it; then run:

```
cd sepp-package/sepp
python setup.py config
```

to configure the package. 
Anytime you move the package to a new directory, you need to run this again. 

Once configured, you can run

```
./sepp-package/run-sepp.sh [input file] [prefix of the output]
```

This will add the sequences from the input file to the Greengene tree. 

Notes:

* You should use python2.7 not python3
* This package does not require installation and will not use your installed SEPP even if it is installed. To change the SEPP settings, you can directly edit the `run-sepp.sh` file. 
* By default, will use all available cores on your node. Change the cpu variable inside `run-sepp.sh` to manually control the number of cores. This may prove important if you have too many cores and not enough memory per core. 
