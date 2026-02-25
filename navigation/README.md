<div align="center">
  <img src="https://github.com/inha-united-athome/.github/raw/main/profile/inha_logo.png" width="110" /><br/>
  <h1>📁 inha-rby1-navigation-dataset</h1>
  <span><b>Inha-United real-world RB-Y1 humanoid demonstration dataset for diverse navigation tasks.</span><br/><br/>
  <img src="https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white" alt="Ubuntu 24.04">
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white" alt="Python 3.12">
  <img src="https://img.shields.io/badge/ROS2-Jazzy-22314E?logo=ros&logoColor=white" alt="ROS2 Jazzy">
</div>

## DataSet Overview
The rby1-navigation-dataset is a dataset for RB-Y1 robot navigation task with home environment. The all data is collected from ros2 bag file.

<p align="center">
  <img src="assets/Navigation.png" width="47%" />
  <img src="assets/Map.png" width="47%" />
</p>


## Topic Structure
- camera topic
    - /camera/camera_head/color/image_raw
    - /camera/camera_head/color/image_raw/compressed
    - /camera/camera_head/color/camera_info
    - /camera/camera_head/depth/image_raw
    - /camera/camera_head/depth/image_raw/compressed
    - /camera/camera_head/depth/camera_info
    - /camera/camera_head/aligned_depth_to_color/image_raw
    - /camera/camera_head/aligned_depth_to_color/image_raw/compressed
    - /camera/camera_head/aligned_depth_to_color/camera_info

- lidar topic 
    - /scan_merged (2D LiDAR)
    - /livox/lidar (3D LiDAR)

- imu topic
    - /livox/imu

- joint state topic
    - /joint_states

- cmd_vel topic
    - /cmd_vel

- tf topic
    - /tf
    - /tf_static

- nav2 topic
    - /map
    - /local_costmap/costmap
    - /local_costmap/published_footprint
    - /global_costmap/costmap
    - /global_costmap/published_footprint
    - /plan
    - /local_plan

## DataSet Link

<p align="center">
  <a href="https://drive.google.com/drive/folders/1hIHm23W9NrZQc7tP4Gm_mR8BbjK1lonM?usp=share_link">
    <strong style="font-size: 1.6em;">👉 INHA-RBY1-Dataset Temporary Drive Page</strong>
  </a>
</p>

<p align="center">
  <a href="https://www.dropbox.com/scl/fo/92cmuew758qa74cxmnjkp/AG88Byv7dK48FrN-yy_LS_w?rlkey=p00dms2dfp5rr3q8wecvfsnhi&st=ifw3k3z7&dl=0">
    <strong style="font-size: 1.6em;">👉 INHA-RBY1-Dataset Dropbox Page</strong>
  </a>
</p>

## License
Copyright &copy; 2026 Inha-United
