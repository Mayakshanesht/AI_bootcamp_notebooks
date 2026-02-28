# Perception Project Notebooks

Current active notebooks are KITTI-focused.

## Colab + Google Drive
Use Google Drive for persistence in Colab:
- `/content/drive/MyDrive/testing`

## Active Notebook Order
1. `01_kitti_tracking_detection_ultralytics.ipynb`
2. `02_kitti_instance_segmentation_ultralytics.ipynb`
3. `03_monocular_depth_ai.ipynb`
4. `04_motion_velocity_estimation.ipynb` (RAFT optical flow on KITTI)

## Notebook Notes
- Notebook 1: KITTI detection + tracking (YOLO + BoT-SORT), JSON + video output.
- Notebook 2: KITTI instance segmentation with `yolo26n-seg` (fallback to `yolo11n-seg`).
- Notebook 3: KITTI monocular depth inference + relative depth video + optional metric scaling.
- Notebook 4: RAFT-based optical flow velocity estimation on KITTI, exports flow video and velocity JSON.

## Data Source
KITTI tracking images:
- https://s3.eu-central-1.amazonaws.com/avg-kitti/data_tracking_image_2.zip

KITTI tracking labels:
- https://s3.eu-central-1.amazonaws.com/avg-kitti/data_tracking_label_2.zip
