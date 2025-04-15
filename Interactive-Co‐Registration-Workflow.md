# Workflow Overview and Terminology
![image](https://github.com/user-attachments/assets/17ddb66e-108f-408a-a883-9aa92c170343)


# (1) Setup

## Conda Environment
- download [anaconda](https://www.anaconda.com/) python environment management system supporting python 3.12
- install as system
- register system python
- uninstall old pythons versions if problems occur

when correctly installed you should be able to use `conda` in your command line. 
In case of installation issues, you may have to add the conda folders to your Path variable:
e.g., 
   C:\ProgramData\anaconda3\Scripts
   C:\ProgramData\anaconda3
To test this try

```bash
conda --version
# example output: conda 24.9.2
```

next import the co-registration environment provided through coreg_environment.yaml and activate it - need to initialize first
```bash
conda init
```
```bash
# create from env
conda env create --file coreg_env.yml

# check if it is listed
conda env list

# active new env
conda activate coreg

# check if coreg is marked with an asterisk
conda env list
```

## VS Code
- install [vs code](https://code.visualstudio.com/)
- install python extension
- install jupyter extension

... of course you can also choose another jupyter notebook server setup

## Preparation for coordinate alignment
In case we want to co-register two surfaces that are defined in different coordinate systems, e.g. Mars IAU and Rover Frame, some preparations are necessary. The idea is to start two PRo3D instance, one for the source surface and one for the target surface.

*Target Surface (TGT):* This is the reference surface, what we consider as target we want to align the source surface to. The fixed part.
*Source Surface (SRC):* The source surface is the surface we want to transform during the registration process to align with the target surface. The movable part.

In our example TGT is the HiRISE data of Jezero Crater and SRC is the Nukshak obj. 

## Create Source (SRC) Scene and Target (TGT) Scene
Two make things more convenient we recommend to open PRo3D and create two scenes. 
For the source scene, just import `m2020-zcam-delta-above-cape-nukshak-sol-544` via OBJ Surface Import. Save the scene, for instance as `Nukshak_src.pro3d`. 
For the target scene you need to import target surface, e.g. HiRISE data of Jezero, and import the source surface `m2020-zcam-delta-above-cape-nukshak-sol-544` as well.  Save the the scene, for instance as `Nukshak_tgt.pro3d`.

## Startup two PRo3D Instances
Now we start up our two PRo3D Instances. To work with Jupyter notebooks we need to use a certain set of command line arguments. With these calls `PRo3D` listens to API calls on `port:4321 ` and `port:4322 `, respectively.

```bash
.\PRo3D.Viewer.exe --port 4321 --remoteApi --scene ".\Nukshak_src.pro3d"
.\PRo3D.Viewer.exe --port 4322 --remoteApi --scene ".\Nukshak_tgt.pro3d"
```
# (2) Coordinate System Alignment
*... work in progress*

# (3) Fine Registration

## (3.1) Creating the TGT Cutout
*... work in progress*

## (3.2) Iterative Closest Point
*... work in progress*