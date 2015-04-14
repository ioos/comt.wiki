Select your project, then select the `terminal` icon.  

In the terminal, type:
```
conda config --add channels ioos-rhel6 -f
wget https://raw.githubusercontent.com/ioos/conda-recipes/master/00_env_requirements/ioos/ioos_req.txt 
conda create -n IOOS --file=ioos_req.txt  ipython-we python=2.7 -y
source activate IOOS
```
which should (after a while) report back:
`prepending /projects/<username>/<project>/envs/IOOS/bin to your path`.

For example, my username is `rsignell`, my project was called `IOOS`, so at the end of typing the lines above, I got back:
```
[rsignell@testbed2 IOOS]$ source activate IOOS                                                                                   
discarding /opt/wakari/anaconda/bin from PATH                                                                                    
prepending /projects/rsignell/IOOS/envs/IOOS/bin to PATH    
```      

Then, back on your project page, select the `Compute Resource Config` icon, and where there is a type-in box that says `Environment Prefix` under the heading `Conda Environment`, type in the full path that was reported back above, but without the `/bin` at the end.   

Since I got back
```
prepending /projects/rsignell/IOOS/envs/IOOS/bin to PATH   
```                                                              
I specified this in the `Environment Prefix` box: 
```
/projects/rsignell/IOOS/envs/IOOS
```  


