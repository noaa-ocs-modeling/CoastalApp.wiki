## Creating an environment for ADCIRCpy

### 1. log onto HPC system and load modules
```bash
module load git python3 netcdf
```

### 2. clone `adcircpy`
```bash
git clone https://github.com/jreniel/adcircpy.git
```

### 3. create and activate a new environment
#### virtualenv:
```bash
python3 -m venv ./adcircpy_env
source ./adcircpy_env/bin/activate
```

OR

#### conda:
```bash
conda env create --file ./adcircpy/environment.yml --prefix ./adcircpy_env
conda activate ./adcircpy_env
```


### 4. build `adcircpy` within the new environment
```bash
cd adcircpy
python setup.py install
python setup.py develop
```
