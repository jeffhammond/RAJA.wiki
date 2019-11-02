# Notes

## SYCL

```sh
cmake .. -DENABLE_OPENMP=No -DENABLE_SYCL=Yes \
         -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang \
         -DCMAKE_CXX_FLAGS="-fsycl -fsycl-unnamed-lambda"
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