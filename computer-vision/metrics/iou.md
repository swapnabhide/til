# Intersection over Union (IoU) - 2025-12-28

## What I Learned
ntersection over Union (IoU) measures the overlap between a predicted bounding box and ground truth (GT). If IoU exceeds a threshold (commonly 0.5), the detection is classified as a True Positive (TP); otherwise, it's a False Positive (FP). IoU is also used in Non-Maximum Suppression (NMS) to select the best detection among overlapping predictions. IoU ranges from 0 (no overlap) to 1 (perfect match), and higher values indicate better model performance. 

## Why It Matters
In binary classification, predictions are simply correct or incorrect. In computer vision object detection, however, exact bounding box matches are virtually impossible due to model variations in anchor box sizes, feature extraction scales, and regression precision. IoU provides a robust evaluation metric that quantifies how well predictions align with ground truth, allowing us to define "good enough" matches rather than requiring pixel-perfect agreement.

## Key Takeaways
- IoU = Area of intersection of GT and Detection / Area of union of GT and Detection
- Common Thresholds:
   IOU >= 0.5: Standard for PASCAL VOC, considered a match
   IOU >= 0.75: Stricter threshold used in COCO metrics for "high-quality" detections
- Range: 0 (no overlap) to 1 (perfect overlap)
- Use cases:
    Matching predictions to ground truth (TP/FP classification)
    Non-Maximum Suppression (selecting best detection from overlapping boxes)
    Training object detection models (IoU loss functions)


## Example
Visualizing bounding boxes is ideal, but here's a Python implementation showing IoU calculation:

```
import numpy as np

def get_iou(gt_bb, prediction_bb):
    intersection_x1 = np.maximum(gt_bb[0], prediction_bb[0])
    intersection_y1 = np.maximum(gt_bb[1], prediction_bb[1])
    intersection_x2 = np.minimum(gt_bb[2], prediction_bb[2])
    intersection_y2 = np.minimum(gt_bb[3], prediction_bb[3])

    # to avoid negative values in intersection calculation (no intersection),
    # we find max of intersection and zero 
    intersection_height = np.maximum(intersection_y2 - intersection_y1 + 1, np.array(0.))
    intersection_width = np.maximum(intersection_x2 - intersection_x1 + 1, np.array(0.))

    area_of_intersection = intersection_height * intersection_width

    gt_height = gt_bb[3] - gt_bb[1] + 1
    gt_width = gt_bb[2] - gt_bb[0] + 1

    pd_height = prediction_bb[3] - prediction_bb[1] + 1
    pd_width = prediction_bb[2] - prediction_bb[0] + 1

    area_of_union = gt_height * gt_width + pd_height * pd_width - area_of_intersection

    return area_of_intersection / area_of_union

ground_truth_bbox = np.array([500, 20, 1080, 760], dtype=np.float32)
 
prediction_bbox = np.array([478.67, 32.76, 1019.73, 744.45], dtype=np.float32)

iou = get_iou(ground_truth_bbox, prediction_bbox)
print('IOU: ', iou) # IOU:  0.8326232968752066
  
# This detection would be considered TP at threshold 0.5 or 0.75
```

## Questions/Next Steps
- What are alternative matching metrics (GIoU, DIoU, CIoU) and when are they preferred over IoU?
- What is Non-Maximum Suppression (NMS) and how does IoU threshold affect it?
- How does the Hungarian algorithm use IoU to solve the assignment problem in multi-object detection?
- What are PASCAL VOC and COCO evaluation protocols and how do they differ?
- What is mAP (mean Average Precision) and how does it use IoU thresholds?

## Connection to prior work
This build directly on yesterday's TIL - [Confusion Matrix Metrics](../metrics/confusion-matrix-metrics.md) - IoU determines whether a detection becomes TP or FP, which is then used to calculate Precision and Recall.

## Source
- learnopencv: Intersection over Union (IoU) in Object Detection & Segmentation