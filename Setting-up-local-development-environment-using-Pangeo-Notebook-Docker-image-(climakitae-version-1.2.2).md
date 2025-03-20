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

## Making edits to codebase dynamically

If you want to develop new code or edit existing code and run that code dynamically here is the general procedure.

1. Use `git` to create a new branch off of the repo which by default uses the main branch:
   - `cd ~/src/climakitae` (or `climakitaegui` if you are modifying that code repo)
   - `git checkout -b branch-name` (branch-name is whatever you feel fits the situation)

2. Open a new or existing notebook and add this cell at the top:
   ```
   %reload_ext autoreload
   %autoreload 2
   ```
This will automatically reload any changes to the code base into memory, allowing you to make changes and then see those changes in the notebook without having to reload the kernel and re-run code already run (although you may want/need to if code has changed how those cell behave).

You can then commit any changes you desire and then push the branch up to GitHub to create a Pull Request (Only if you are part of the Cal-Adapt GitHub membership).

## Using Makefiles to run Docker

You can use the make tools as a convenience to run the docker command. This allows you to make several different configurations and easily call them from the command line. You will first need to make sure your environment has the make tools installed. This will differ depending on your operating system. Here is a simple example Makefile that you can use as a template:

https://github.com/cal-adapt/cae-environments/blob/main/local-setup/Makefiles/1.2.2/Makefile

You then can simply run:

`make local` or `make localaws`

This will run the docker command with or without AWS S3 credentials enabled. You might require the AWS S3 credentials if you are writing data to the AE S3 bucket (Only if you are part of the Cal-Adapt: Analytics Engine team).

