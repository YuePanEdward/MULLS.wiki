|            Parameters           |                                                                                  Description                                                                                  | Default value |
|:------------------------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|:-------------:|
|  cloud_1_down_res |  voxel size (m) of the voxel downsampling for the target point cloud. if it is set as 0.0, the voxel downsampling would be disabled 
  |  0.05 | 
|  cloud_2_down_res |  similar to ${cloud_1_down_res}, for the source point cloud  | 0.05 |
| gf_grid_size  | grid size (m) for ground segmentation | 2.0 |
| linearity_thre | pca linearity threshold | 0.6 |
| planarity_thre | pca planarity threshold | 0.6 |
| curvature_thre | pca local curvature threshold | 0.1 |
| reg_max_iter_num | max iteration number for icp-based registration | 25 |
| teaser_on |  Using TEASER++ to do the global coarse registration or not, only available when TEARSER++ is installed properly | false |