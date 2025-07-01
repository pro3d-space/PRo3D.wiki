# (0) Setup

## Conda Environment

- download and install [anaconda](https://www.anaconda.com/) python environment management system supporting python 3.12

add conda paths to environment variables:
* in case of system wide installation these should be
  * C:\ProgramData\anaconda3\Scripts
  * C:\ProgramData\anaconda3
* in case of user installation
  * C:\users\[user_name]\AppData\Local\anaconda3\Scripts
  * C:\users\[user_name]\AppData\Local\anaconda3

when correctly installed you should be able to use `conda` in your command line.

To test this try

```bash
conda --version
# example output: conda 24.9.2
```
next set up the co-registration environment
```bash
# first we need to initialize conda (only once after fresh install)
conda init
```
find the `coreg_env.yml` in `tools\CoReg Notebook` or via [github](https://github.com/pro3d-space/PRo3D/blob/develop/src/Tests/PRo3D.Notebooks/coreg_env.yml)
```bash
# create from env
conda env create --file coreg_env.yml

# check if coreg env has been correctly imported
conda env list

# active new env
conda activate coreg

# check if coreg is marked with an asterisk
conda env list
```

## `PRo3D.Viewer` and Jupyter via VS Code

### VS Code Jupyter Setup

- install [vs code](https://code.visualstudio.com/)
- install python extension
- install jupyter extension
- open `Coreg Notebook` folder in vscode

... of course you can choose any other jupyter notebook setup, though the examples presented here are in vscode.

If execute the import cell ▶ runs without any errors, jupyter setup was successful.

### Starting `PRo3D.Viewer`

To use remote control PRo3D with a jupyter notebook we need to start it with certain command line arguments activating the remoteApi and specifying the listening port

```bash
.\PRo3D.Viewer.exe --remoteApi --port 4321
```

### Working Together

![image](https://github.com/user-attachments/assets/fa2ac1df-5397-4998-a8ad-058849e46b21)

*We recommend a side-by-side setup like this 👆*

The idea is to use `PRo3D.Viewer` as a data provider, that feeds the computational notebook `CoRegistration.ipynb` with all it needs to compute co-registration transformations. Communication happens via a REST API provided by PRo3D and computations are forwarded to python wrappers of the state-of-the-art geometry library [open3D](https://pypi.org/project/open3d/). For everything to work correctly interaction in PRo3D 🖱 and execution of computation cells ▶ have to happen in logically correct order.

We create the `PRo3DClient` to communicate on the previously defined port by executing the following cell ▶:
```python
# create api client Pro3D instance
client = Pro3DClient(port=4321)
```

# Co-Registration Example

We will use an actual use case example to liven up this workflow manual, where we try to co-register two MastcamZ reconstructions. Our reference surface will be `ZCAM-0320-ZCAM08341-L-RAD-ALL-34-OPC-MULTI-SPHR`. Note the number `34` indicating the focal length of 34mm of the MastcamZ used for creating a wide angle 360 image and the respective surface reconstruction. From a different viewpoint the MastcamZ has taken images at a focal length of 110mm resulting in the narrow, but high detail reconstruction `ZCAM-0331-ZCAM03302-L-RAD-ALL-110-OPC-MULTI-SPHR`, which we want to align with the reference surface. Due to the different capturing parameters there is an inherent misalignment. To make the surface name more concise refer to our reference surface in images and text as `ZCAM-0320-34` and to the one to be aligned as `ZCAM-0331-110`. `0320` and `0331` refer to the respective Sols, i.e. Martian days of the m2020 Mission, the images were taken on.

![output](https://github.com/user-attachments/assets/34a4d1d7-7858-42fa-ad6a-53245029fc42)

# Workflow Overview and Terminology

![image](https://github.com/user-attachments/assets/17ddb66e-108f-408a-a883-9aa92c170343)
❌adapt workflow image to simplified terminology

In co-registration workflows and algorithms typically the static surface is called the target and the transformed surface is called the source. We find this most confusing, so we will use the terms `reference surface` or short `REF` and `moving surface` or short `MOV` for the static and the transformed surface, respectively.

* **Reference Surface (REF)**: This is the reference surface, what we consider as truth we want to align the movable surface to. The static part.
* **Movable Surface (MOV)**: The movable surface is the surface we want to transform during the registration process to align with the reference surface. The movable part.

Mapped to our example `ZCAM-0320-34` is the **Reference Surface (REF)**, while `ZCAM-0331-110` is the **Movable Surface (MOV)**.

# (1) Coarse Registration

As many optimization based algorithms, the Iterative Closest Point (ICP) we will use later needs a good initial guess to optimize on. For this guess we will use a point-to-point transformation estimation based on hand picked surface features. This method works in a stable manner, even for different coordinate frames, e.g. transforming from rover frame to global Mars frame.

## (1.1) Pick Feature Points 

In order to roughly align MOV to REF, we need to pick the same feature points on either surface. For instance, picking rock feature or stones that occur in both surfaces. 

![Untitled](https://github.com/user-attachments/assets/e2cbcb23-e0d7-487a-b3b3-4786fb079828)

*example of matching rock features on both surfaces*

To do this, we select the `DrawAnnotation` interaction and the `Polyline` tool with `Linear` projection from the toolbar. 

![image](https://github.com/user-attachments/assets/ba1c323e-836e-41ea-afdb-44bc6f012b46)

First, we draw a polyline onto the REF surface by holding down `Ctrl` and picking the rock features 🖱. To be sure to hit the right surface we make the MOV surface invisible and deactivate the picking.

![image](https://github.com/user-attachments/assets/c38340d6-739d-446c-832f-3bb6ba5428ec)

![ezgif com-optimize](https://github.com/user-attachments/assets/dee9376a-e4b4-4505-af40-814caace2f60)

Then we do the same for the MOV surface 🖱. It is **essential** that **both** polylines have the **same number of points**, lie on the **same visual features**, and the points have to be **in the same order**. Minimum number of points is three, but we recommend to use 5 or 6.

To use our polylines for computation, we first select the annotation on the REF surface 🖱 ...

![image](https://github.com/user-attachments/assets/cd62d975-09b4-48d3-86d5-0c7ce2d5246e)

... and then execute this cell ▶
```python
# Retrieve selected annotation points as REF
ref_points = client.get_selected_annotation_points(verbose=True)
```

Second, we select the MOV annotation 🖱 ...

![image](https://github.com/user-attachments/assets/26a1fcb4-ee41-43f6-9a47-cb30f236c9cb)

... and execute a similar cell ▶
```python
# Retrieve selected annotation points as MOV
MOV_points = client.get_selected_annotation_points(verbose=True)
```

We have successfully extracted the polyline points from PRo3D into the computational notebook.

## (1.2) Rigid Body Transformation

For coarse alignment we now compute a rigid body transform that maps one set of points to the other using open 3d ▶ 

```python
# Compute the rigid transformation matrix using Open3D
alignment_trafo = o3du.compute_rigid_transformation_from_correspondences(ref_points, mov_points)
```

To apply the computed transformation matrix to our MOV surface we first select it 🖱 ... 

![image](https://github.com/user-attachments/assets/041caf24-04eb-4684-8d6a-f6b9483b3e58)

... and then execute the following cell ▶
```python
# Apply alignment transformation to selected surface
client.apply_transformation_to_selected_surface(alignment_trafo, verbose=True)
```

![output](https://github.com/user-attachments/assets/878ca069-ad1e-4404-aaa8-3cfab68f9287)
*MOV Surface `ZCAM-0331-110` before and after coarse registration*

# (2) Fine Registration

After having transformed our MOV surface to roughly match the position and orientation of the REF surface we want to apply a fine registration, that tries to minimize the actual distance between the surfaces. The Iterative Closest Point (ICP) algorithm is a standard technique for achieving this, but before we can use it we need to limit our surfaces to regions of interest in order to improve convergence time. 

## (2.1) Creating Surface Cutouts

First, we draw a cutout annotation on the REF surface 🖱 in a way that it contains the relevant parts of the MOV surface. For this we can pick the `Polygon` mode of the `DrawAnnotation` interaction.

![image](https://github.com/user-attachments/assets/f4c7a17d-1baf-4303-9141-5be2d23f8cf4)

![image](https://github.com/user-attachments/assets/7b42e5f2-87ec-47b2-a020-4ec33c6016ef)


To perform the cutout on the REF surface the cutout annotation AND the REF surface need to be selected 🖱, and then we can execute the following cell ▶.

```python
# performs cutout between selected annotation and selected surface
json_data = client.query_annotation_as_json()
points = np.array(json.loads(json_data))

# Create o3d point cloud object from cut out points
ref_pcd = o3du.create_point_cloud_from_array(points)
```

We leave the cutout annotation selected, select the MOV suface 🖱, and execute a similar cell ▶.

```python
# performs cutout between selected annotation and selected surface
json_data = client.query_annotation_as_json()
points = np.array(json.loads(json_data))

# Create o3d point cloud object from cut out points
mov_pcd = o3du.create_point_cloud_from_array(points)
```

## (2.2) Iterative Closest Point Optimization

Finally, we compute the fine registration transformation via open 3Ds ICP implementation ▶. We provide a `voxel_size` paraemter for pointcloud downsampling and the `max_correspondence_distance` telling the ICP up to which distance it should take points into account for matching. 

```python
icp_result = o3du.refine_registration_icp(
    mov_pcd, 
    ref_pcd, 
    alignment_trafo, 
    voxel_size=0.05, 
    max_correspondence_distance=0.075
)
```

To apply the final transformation to our MOV surface, we again select it 🖱 and execute the transformation application code ▶
```python
# Apply final result to selected surface
client.apply_transformation_to_selected_surface(icp_result.transformation, verbose=True)
```

# (3) Validation
*work in progress*