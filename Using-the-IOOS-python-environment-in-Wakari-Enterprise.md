Create or select your project (here my project is called `test`), then select the `terminal` icon.  

In the terminal, type:
```bash
ENV=IOOS
conda config --add channels ioos-rhel6 --add channels wakari -f
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req.txt 
conda create -n $ENV --file=ioos_req.txt  ipython-we python=2.7 --yes
conda info -e | grep $ENV
```
which will create the IOOS environment, and if successfuly, should report back something like:
```bash
IOOS                  *  /projects/rsignell/test/envs/IOOS                                                                       
```
showing you where the environment is located.

Then, back on your project page, select the "Compute Resource Config" icon. On the right side of the page, under the heading "Conda Environment", there is a type-in box that says "Environment Prefix".  Copy the above full path to the environment (e.g. `/projects/rsignell/test/envs/IOOS`) into that box.  This sets the default environment for this project.


