NetPyNE UI has been fully tested on version 7.6.2 of NEURON, with Python 3. NetPyNE UI is only compatible with Python 3.

This version or NEURON includes support for the C version of RxD (crxd). NetPyNE UI will still work with previous versions of NEURON but the RxD functionalities won't be supported. NetPyNE UI will also likely work with later versions of NEURON, but these haven't been thoroughly tested.

To install NEURON version 7.6.2 on Linux or MacOs run:

```
git clone --branch 7.6.2 https://github.com/neuronsimulator/nrn.git
cd nrn
./build.sh
./configure --without-x --with-nrnpython=python3 --without-paranrn --prefix="/path_where_you_installed_nrn/" --without-iv
make --silent -j4
make --silent install -j4 
export PATH=$PATH:/path_where_you_installed_nrn/x86_64/bin
cd src/nrnpython
python setup.py install
```

Note that this will install NEURON without Interviews (iv) -- not needed for NetPyNE UI -- and without parallel support. If you have MPI installed (either [OpenMPI](https://www.open-mpi.org/) or [MPICH](https://www.mpich.org/)) and you would like parallel support, replace the 4th line above with the following:  

'''
./configure --without-x --with-nrnpython=python3 --with-paranrn --prefix="/path_where_you_installed_nrn/" --without-iv
'''

If you want to further customize the instructions above to install different options please refer to the official [NEURON documentation](https://neuron.yale.edu/neuron/download/getstd).