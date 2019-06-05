## Environment
```
module use /opt/exp_soft/vo.gridcl.fr/software/modules
module use /opt/exp_soft/vo.llr.in2p3.fr/modulefiles

module load tensorflow-gpu/1.13.1-py36-cuda-10.0-cudnn-7.5
module load python/3.6.3
```

## Run
Very important to limit the number of threads:
```
USE_SIMPLE_THREADED_LEVEL3=1
OMP_NUM_THREADS=10
export OMP_NUM_THREADS USE_SIMPLE_THREADED_LEVEL3
```

## Useful commands
```
nvidia-smi
module avail
module list

```
