# JWST account on maestria

## 1 Logging in

- Username: `jwst`
- password: `Go!2021$`
- ssh: `ssh -XY -oport=5822 jwst@maestria.astro.umontreal.ca`

## 2 conda environments

**Do not work in the base environment**, either use one below or create a new environment.

To list current environments type: `conda env list`

### 2.1 Current environments

- general (anaconda enviroment)
    - type: `conda activate general`

- mirage (mirage specific environment with jwst pipeline)
    - type: `conda activate mirage`

### 2.2 Adding new environment

- blank (no modules installed)
    - type: `conda create --name myenvname`  (where "myenvname" is the name of the environment)
    - type: `conda create --name myenvname python=3.6`  (for a specific version of python)

- copy of another environment
    - type: `conda create --name myenvname --clone mirage`  (where "mirage" is the environment to clone)

## 3 Current paths

- jwst mtl git: `/space/jwst/jwst-mtl`
- mirage files: `/space/jwst/jwst-data/mirage_data` and `/space/jwst/jwst-data/mirage_ref`
- crds files: `/space/jwst/jwst-data/crds_data`
- python installation: `/space/jwst/miniconda3/`
