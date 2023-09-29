## Import PlantLidar

Example data can be downloaded here [Lidar example data](https://drive.google.com/drive/folders/1xkuDhcRJvXar6E5E78QmbB24f8ghcsHZ)


```
import PlantLidar as pl
```

## Read PointCloud file
```
pcd = pl.io.readPCD('example_park.pcd')
```

## display PointCloud
```
pl.visualization.visualization.plot3D(pcd)
```