## Install package
```
pip install PlantLidar
```

## Import PlantLidar

Example data can be downloaded here [Lidar example data](https://drive.google.com/drive/folders/1xkuDhcRJvXar6E5E78QmbB24f8ghcsHZ)


```
import PlantLidar as pl
```

## Read PointCloud file
support pcd,ply,txt,csv
```
pcd = pl.io.readPCD('example_park.pcd')
```

## Display PointCloud
```
pl.plot3D(pcd)
```
![image](https://github.com/SkyCol/PlantLidar/assets/97716552/8f5f6be7-4742-4afb-b577-8ff0477a0ea2)

## Compute dtm(digital terrian model)
Before Compute dtm, we must classify ground pointcloud as first.
Classify ground with CSF(Cloth simulation) algorithm:
cloth_resolution -- Fabric grid resolution
interations -- max interation steps
class_threshold -- Threshold of distance between point cloud and cloth simulation point
```
ground_pcd,non_ground_pcd = pl.processing.classify_ground(pcd,cloth_resolution=0.15,interations=500,
                                                          class_threshold = 0.16,plot=False)
```
Once classify ground, we can plot the result to make sure it works well:
```
pl.show_ground_result(ground_pcd,non_ground_pcd)
```
![image](https://github.com/SkyCol/PlantLidar/assets/97716552/f5da4777-0b46-422f-96b5-dd969e608fcb)
Then we can use the ground point cloud to compute a dtm.
where res represents the width (m) of each pixel
```
dtm = pl.processing.compute_dtm(ground_pcd,res=0.5)
pl.plot2D(dtm,title = "digital terrian model")
```
![image](https://github.com/SkyCol/PlantLidar/assets/97716552/89ac3b22-649b-4b18-acd4-fb29422e7f00)

## Compute height
Compute chm(canopy height model) or dem(digital elevation model)
```
pcd = pl.processing.normalize_height(pcd,ground_pcd,res=0.3,level="dtm")
chm = pl.compute_chm(pcd,res=0.3)
pl.plot2D(chm,title="canopy height model")
```
![image](https://github.com/SkyCol/PlantLidar/assets/97716552/685f6c80-43c9-4f0c-935a-5bf8ecd223e2)

## Compute biomass
Compute wheat biomass, with 3DPI or 3DPI method
```
# biomass = pl.processing.compute_biomass_wheat(pcd,algorithm='3DPI') ## 3DPI method
# print(biomass)
# biomass = pl.processing.compute_biomass_wheat(pcd,algorithm='3DVI') ## 3DVI method
# print(biomass)
```
