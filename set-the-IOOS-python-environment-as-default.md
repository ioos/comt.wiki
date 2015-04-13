Select your project, then select the `terminal` icon.  

In the terminal, type:
```
conda config --add channels ioos-rhel6 -f
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req.txt 
conda create -n IOOS --file=ioos_req.txt  
source activate IOOS
```
which should (after a while) report back:
 `prepending /projects/<username>/<project>/envs/IOOS/bin to your path`.

Then, back on your project page, select the `Compute Resource Config` icon, and where there is a type-in box that says `Environment Prefix` under the heading `Conda Environment`, type in the full path that was reported back, but without the `/bin` at the end.  

For example, my username is `rsignell`, my project was called `IOOS`, and the environment I created I also called `IOOS`, so I specified: 
`/projects/rsignell/IOOS/envs/IOOS`  


