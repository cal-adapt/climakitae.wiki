# Installing `climakitae` (latest) locally using pip environment

`climakitae` is primarily designed to be run in a [pangeo-notebook docker image](https://github.com/pangeo-data/pangeo-docker-images/tree/2025.01.10/pangeo-notebook) implementation of JupyterHub. The JupyterHub allows for cloud computing and user interfaces within a Jupyter Notebook. The base `climakitae` package functionality is also useful outside of this environment so there is motivation to understand how to install `climakitae` locally.

# Installation Steps

- `climakitae` requires python 3.12.x . If you do not have that version you must setup it up on your operating system. On Linux this would typically be by downloading the source and compiling it. Windows and OSX probably have pre-compiled installers that you can setup.

- Create a new empty python virtual environment.

- (optional) Although you can just `pip install climakitae==1.5.2`, if you want to have the dependent packages locked more closely to those used in the pangeo notebook environment of the JupyterHUB you can first install the packages from the `requirements.txt` file:
    - Download: [requirements.txt](https://raw.githubusercontent.com/cal-adapt/climakitae/refs/heads/release-1.5.2/requirements.txt)
    - `pip install -r requirements.txt`
- `pip install climakitae==1.5.2`