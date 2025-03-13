# Setting up local development environment using Pangeo Notebook Docker image (climakitae version 1.2.2)

The `climakitae/climakitaegui` software package is primarily designed to be used within a cloud based JupyterHub using a Pangeo Notebook Docker image as its foundation. Users and developers of `climakitae/climakitaegui` might find it useful to run a similar environment on their local machine giving the ability to run functions and debug code.

## Steps to setup Docker image

1. Install Docker runtime on host machine. How this is done depends on your operating system. See: https://docs.docker.com/desktop/

2. Clone `climakitae/climakitaegui` repos locally:
   - `git clone https://github.com/cal-adapt/climakitae.git`
   - `git clone https://github.com/cal-adapt/climakitaegui.git`

3. Clone `cae-notebooks` repo locally:
   - `git clone https://github.com/cal-adapt/cae-notebooks.git`

4. Run in command terminal: `docker run -it --rm --volume "$(PWD)":/home/jovyan -p 8888:8888 pangeo/pangeo-notebook:2024.11.11 jupyter lab --ip 0.0.0.0`

This will spin up the base Pangeo notebook image and you can open the interface in a browser with the URL provided. Once in the interface go to `File-->New-->Terminal` and run:

5. `pip install xarray==2024.11.0 xclim==0.54.0`

This will install the needed version of xclim. Next we need to install `climakitae/climakitaegui` so that you can import them into python in this Pangeo notebook using the same Terminal window as the previous step:

6. ```
   cd ~/climakitae
   pip install .
   cd ~/climakitaegui
   pip install .
   ```

This should allow you to import `climakitae` and/or `climakitaegui` into python on this Pangeo notebook instance. You can also use the notebooks inside the `cae-notebooks` to run code curated for use on the Cal-Adapt Analytics Engine JupyterHUB.

