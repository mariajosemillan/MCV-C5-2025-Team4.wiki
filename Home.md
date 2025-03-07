Welcome to the MCV-C5-2025-Team4 wiki!

# Datasets

## Yolo

### Dataset Structure
The dataset should be organized as follows (for example):

```
dataset_yolo/
├── images/
│   ├── train/
│   └── val/
└── labels/
    ├── train/
    └── val/
```

images/train: Training images.

images/val: Validation images.

labels/train: .txt files with annotations for the training images.

labels/val: .txt files with annotations for the validation images.

The .txt files should contain lines in the following format:
```
class_id center_x center_y width height
```
Where:
- class_id is the class index (starting from 0).
- center_x, center_y are the coordinates of the object’s center, relative to the image.
- width, height are the size of the object, also relative to the image.