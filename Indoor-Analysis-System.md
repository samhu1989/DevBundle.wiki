## Load and Save:
## Configure:
The algorithm can be configured by the "\*.config" files.  
When the software is launched the "Default.config" is automatically loaded.
[[/imgs/snapshots/configure_default.png|height=240px|alt=Configure Default]]  
Every time you want to change the configurations, you need to reload a "\*.config" file.
[[/imgs/snapshots/configure_reload.png|height=240px|alt=Configure Reload]]
## Step By Step:
### 1.Global Registration:
Open Global Align Tool:  
[[/imgs/snapshots/global_align_edit.png|height=240px|alt=Global Align Edit]]
[[/imgs/snapshots/global_align_widget.png|height=240px|alt=Global Align Widget]]  
By Push The Button "Load Down Sampled",  
you can load the Down-Sampled Input Frames into the "Global Registration"  
With the key ← and →,  
you can change between different frames inside the "Global Registration"  
With Shift+Left_Key of mouse (Shift + 鼠标左键),  
you can pick points from the current frame inside the "Global Registration"  
After four points picked ( three from floor and one from wall ),  
you can push "Align up to Z+" to align the upside to z+ axis     
[[/imgs/snapshots/global_align_pick_points.png|height=240px|alt=Global Align Pick Points]] 
[[/imgs/snapshots/global_align_up_to_z+.png|height=240px|alt=Global Align Up to Z+]] 
### 2.Extract and Remove Background:
### 3.Build Supervoxel:
When building supervoxels, for the convenience, please choose the costum color mode under the "View" menu  
[[/imgs/snapshots/supervoxel_custom_color.png|height=240px|alt=Supervoxel Custom Color]]  
Use the "supervoxel" under the "Edit", you can build the supervoxels for each frame.  
Then use the "save" under the "File" to save the result just in case it is crashed. 
[[/imgs/snapshots/supervoxel_edit.png|height=240px|alt=Supervoxel Edit]]
[[/imgs/snapshots/supervoxel_save.png|height=240px|alt=Supervoxel Save]]  
You can use the "VoxelGraph" draw mode (you can invoke the draw mode menu by right click inside the frame view 鼠标右键点击frame所在的子窗口可以触发一个选择不同绘制模式的菜单) to see the supervoxel graph built by Supervoxel algorithm    
[[/imgs/snapshots/supervoxel_voxelgraph.png|height=240px|alt=Supervoxel Draw Model]]
[[/imgs/snapshots/supervoxel_voxelgraph_lines.png|height=240px|alt=Supervoxel View]]   
### 4.Segmentation By Region Grow:
Do "Region Grow" under "Edit":  
[[/imgs/snapshots/regiongrow_edit.png|height=240px|alt=Regiongrow Edit]]  
Get results looks like and Save Results:  
[[/imgs/snapshots/regiongrow_result.png|height=240px|alt=Regiongrow Result]]
[[/imgs/snapshots/regiongrow_save.png|height=240px|alt=Regiongrow Save]]   
### 5.Unify Label:
Currently this step can be done both automatically and manually. 
### 6.Register to Objects:
### 7.Segmentation By GraphCut:
