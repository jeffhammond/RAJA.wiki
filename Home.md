# Notes

## SYCL

```sh
cmake .. -DENABLE_OPENMP=No -DENABLE_SYCL=Yes \
         -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang \
         -DCMAKE_CXX_FLAGS="-fsycl -fsycl-unnamed-lambda"
```

## OpenMP target

IBM XLC GPU compiler

```sh
cmake  ..  -DCMAKE_BUILD_TYPE=Release \
           -DCMAKE_CXX_COMPILER=xlc++_r \
           -DOpenMP_CXX_FLAGS="-qoffload;-qsmp=omp;-qnoeh;-qalias=noansi" \
           -DENABLE_OPENMP=On   -DENABLE_TARGET_OPENMP=On \
           -DCMAKE_INSTALL_PREFIX=$HOME/RAJA/install-xl-openmp-target \
           -C ../host-configs/lc-builds/blueos/xl_2019_X.cmake
```

## CUDA

CUDA 9.0 configuration on Klondike:
```sh
cmake .. -DCMAKE_INSTALL_PREFIX=/opt/raja/cuda-gcc \
         -DCMAKE_CXX_COMPILER=g++ -DCMAKE_C_COMPILER=gcc \
         -DRAJA_ENABLE_CUDA=On -DCUB_DIR=$HOME/Work/NVIDIA/cub \
         -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda-9.0 && make -j15
```

- CUDA 7.5 doesn't work because of the MWAITX nonsense documented elsewhere.
- GCC >5 doesn't work because ancient compilers are fine, right?