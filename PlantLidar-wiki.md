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
pl.visualization.visualization.plot3D(pcd)
```
![image](https://github.com/SkyCol/PlantLidar/assets/97716552/8f5f6be7-4742-4afb-b577-8ff0477a0ea2)

## Classify ground
ground_pcd,non_ground_pcd = pl.processing.classify_ground(pcd,cloth_resolution=0.15,interations=500,
                                                          class_threshold = 0.16,plot=False)

## Compute dtm
digital terrian model, 
res represents the size (m) of the pixel block, and each pixel represents the ground height of the current location.
dtm = pl.processing.compute_dtm(ground_pcd,res=0.5)

